## Overview

```
src/api
├── core                      // Axios 인스턴스
│   └── request.ts
├── hooks                     // React Query Wrapper Hooks
│   └── useAuth.ts
└── promises                  // Promise Generators
    └── auth.ts
```

API 호출 방식은 세 단계에 걸쳐 관리됩니다.

1. Axios 인스턴스 생성 및 인터셉터 적용
2. Axios 인스턴스를 사용하여 특정 엔드포인트에 요청을 보내는 함수를 반환하는 Axios Promise Generators
3. Axios Promise Generator를 적용한 React Query Hooks를 래핑하여 반환하는 Custom Hooks

## 1. Axios Instance (src/api/core)

```
src/api/core
└── request.ts      // Back API 요청용 인스턴스
```

### 1. 인스턴스 생성 및 인터셉터 적용

```typescript
// src/api/core/request.ts
...
export const request: GenericInstance = axios.create({
    baseURL: process.env.NEXT_PUBLIC_BACK_END_BASE_URL,
    timeout: 2500,
    headers: { 'Content-Type': 'application/json' },
});

request.interceptors.request.use(
    (config) => {
        const accessToken = store.get(authAtom)?.accessToken;
        if (accessToken) setAuthorizedConfig(config, accessToken);
        return config;
    },
    (error) => {
        return Promise.reject(error);
    }
);

request.interceptors.response.use(
    (response) => {
        if (response.data.results) return response.data.results;
        return response.data;
    },
    (error: AxiosError) => {
        handleError(error);
        return new Promise(() => {});
    }
);
...
```

#### 1. 요청부의 인터셉터

1. 요청 직전, auth 관련 전역 상태를 확인하여 인증 헤더를 설정합니다.

#### 2. 응답부의 인터셉터

1. Status Code에 따라 에러를 핸들링합니다.
2. 에러가 발생하면 Interceptor에서 Promise Chain을 끊습니다.
    1. 예외처리
    2. async 스코프의 흐름이 다음으로 진행하지 못하게 합니다.

## 2. Axios Promise Generators (src/api/promises)

```
src/api/promises
└── auth.ts
```

Axios Promise Generator는,  
엔드포인트 구성에 필요한 정보 또는 요청 패킷에 태울 페이로드를 파라미터로 전달하면  
목표로하는 엔드포인트에 요청을 보내는 Axios Promise를 반환하는 함수입니다.

이 함수는 async/await문 내부에서 단독으로도 쓰일 수 있지만,  
여기서는 React Query Hook에 전달하는 QueryFn/MutationFn 의 용도로 사용합니다.

### 1. 파일 네이밍

파일 이름은 스웨거 상의 엔드포인트명을 따릅니다.

### 2. 예시

1. 쿼리는 데이터와 별개의 파라미터로 받습니다.
2. 정의해둔 스키마 타입을 각 구간에 지정합니다.
    1. 휴먼 에러 방지
    2. 반환될 데이터 타입 지정
3. Axios Promise를 반환합니다.

```typescript
// src/api/promises/surveys.ts
import { request } from '@api'; // Import Axios Instance

const baseUrl = '/surveys'; // Endpoint Base URL

// [Method명]+[Endpoint명] 으로 네이밍합니다.
export const getSurveys = (page: number) => {
    const url = `${baseUrl}`;
    return request.get<ResponseSurveys.Get>(url); // Return Axios Promise
};

export const getSurveysById = (id: number) => {
    const url = `${baseUrl}/${id}`; // Make Endpoint URL using Parameter
    return request.get<ResponseSurveys.GetById>(url);
};

export const postSurveys = (data: RequestSurveys.Post) => {
    const url = `${baseUrl}`;
    return request.post<ResponseSurveys.Post, RequestSurveys.Post>(url, data);
};

export const patchSurveys = (id: number, data: RequestSurveys.Patch) => {
    const url = `${baseUrl}/${id}`;
    return request.patch<ResponseSurveys.Patch, RequestSurveys.Patch>(
        url,
        data
    );
};

export const putSurveys = (id: number, data: RequestSurveys.Put) => {
    const url = `${baseUrl}/${id}`;
    return request.put<ResponseSurveys.Put, RequestSurveys.Put>(url, data);
};

export const deleteSurveys = (id: number) => {
    const url = `${baseUrl}/${id}`;
    return request.delete(url);
};
```

### 3. 요청 및 응답 스키마 타입 적용 방법

🔗 [API 스키마 타입 관리 컨벤션](https://github.com/sookyeongyeom/next-boilerplate/wiki/%ED%83%80%EC%9E%85-%EA%B4%80%EB%A6%AC-%EC%BB%A8%EB%B2%A4%EC%85%98#1-api-%EC%8A%A4%ED%82%A4%EB%A7%88-%ED%83%80%EC%9E%85-%EA%B4%80%EB%A6%AC-srctypesapi)

## 3. React Query Wrapper Hooks (src/api/hooks)

```
src/api/hooks
└── useAuth.ts
```

React Query Wrapper Hook은,  
컴포넌트단에서 사용할 React Query Hook을 엔드포인트별로 모아둔 커스텀훅입니다.

### 1. 파일 네이밍

파일 이름은 use+[엔드포인트명] 형식을 따릅니다.

### 2. 예시

#### 1. React Query Wrapper Hook 작성 방법

다음은 엔드포인트 surveys에 대한 React Query Wrapper Hook, useSurveys 입니다.

1. 해당 엔드포인트의 각 메소드에 대한 React Query Hook을 작성합니다.
    - React Query Hook의 네이밍은 \_+[Axios Promise Generator명]을 따릅니다.
    - 스키마 타입을 지정한 Axios Promise Generator를 QueryFn/MutateFn 으로 사용하므로 응답 타입은 자동 추론됩니다.
2. 모든 Hook을 모아 객체 형태로 반환합니다.

```typescript
// src/api/hooks/useSurveys.ts
export const useSurveys = () => {
    const _getSurveys = (page: number) => useQuery(QueryKeys.surveys, () => getSurveys(page));

    const _postSurveys = useMutation(
        (params: Parameters<typeof postSurveys>) => postSurveys(...params),
        {
            onSuccess: () => queryClient.invalidateQueries([QueryKeys.surveys]),
        }
    );

    ...

    const _deleteSurveys = useMutation(
        (params: Parameters<typeof deleteSurveys>) => deleteSurveys(...params),
        {
            onSuccess: () => queryClient.invalidateQueries([QueryKeys.surveys]),
        }
    );

    return {
        _getSurveys,
        _postSurveys,
        ...
        _deleteSurveys,
    };
};
```

#### 2. React Query Wrapper Hook 사용법

컴포넌트단에서 다음과 같이 사용합니다.

```jsx
// src/components/pages/surveys/SurveysPage.tsx
import { useSurveys } from '@api';

export const SurveysPage = () => {
    const { _getSurveys, _postSurveys, _deleteSurveys } = useSurveys();
    const { data: surveys } = _getSurveys(1);

    ...

    // 전처리 및 후처리를 위해 async/await문 안에서 실행할 때는 mutateAsync 사용
    const requestPostSurveys = async () => {
        await _postSurveys.mutateAsync([{ title, description, abbr }]);
        onCloseModal();
    };

    ...

    return (
        <div>
            <Board
                heads={['ID', '제목', '약어', '작성자', '작성일']}
                bodies={
                    (surveys?.length &&
                        surveys?.map((survey) => [
                            survey.id, //
                            survey.title,
                            survey.abbr,
                            survey.author.name,
                            parseSubmitDate(survey.createdAt),
                        ])) ||
                    []
                }
                viewPath={Paths.surveys}
                onDelete={_deleteSurveys.mutate}
            />
            <Modal
                title="새로운 소주제"
                onCancel={onCloseModal}
                onSubmit={requestPostSurveys}
                isHidden={!isModalOpened}
            >...</Modal>
        </div>
    );
};
```
