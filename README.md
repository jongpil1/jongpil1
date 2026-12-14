# 안녕하세요, Jongpil입니다

Spring Boot로 백엔드를 개발하고, 서비스 변경을 안정적으로 배포할 수 있도록 CI/CD를 개선합니다.

## 대표 프로젝트

### Allright | 부품 통합 ERP

알림 서비스에 일반·긴급 발주 접수 알림을 추가했습니다. 게이트웨이 배포에서는 Jenkins 트리거를 GitHub 웹훅으로 전환하고, 이미지 태그를 갱신할 때 기존 Helm 값이 보존되도록 수정했습니다.

[알림 기능](https://github.com/Hyundai-Parts-Integrated-ERP/server-notification/pull/17) · [Jenkins 웹훅 전환](https://github.com/Hyundai-Parts-Integrated-ERP/server-gateway/pull/1) · [Helm 설정 보존](https://github.com/Hyundai-Parts-Integrated-ERP/server-gateway/pull/5)

### QuantFlow | 투자 자동화 백엔드

정규장 자동매수 주문 스케줄러와 계좌별 일일 손익·매수 횟수 갱신 로직을 구현했습니다.

[자동매수 스케줄러](https://github.com/hyundai-autoever-quantflow/quantflow-backend/pull/18) · [일일 손익 갱신](https://github.com/hyundai-autoever-quantflow/quantflow-backend/pull/16)

### Portfolio | 프로젝트를 설명하는 챗봇

React와 TypeScript로 포트폴리오를 만들고, GitHub 저장소 정보와 README를 참고해 프로젝트 질문에 답하는 Gemini 챗봇을 붙였습니다.

[소스 코드](https://github.com/jongpil1/autoever-1st-project)

## 프로젝트에서 사용한 기술

| 분야 | 기술 | 적용 사례 |
| --- | --- | --- |
| 배포·CI/CD | Kubernetes, Docker, Helm, Argo CD, Jenkins | [Allright 배포 구성](https://github.com/Hyundai-Parts-Integrated-ERP/infra), [Kubernetes 배포 실습](https://github.com/jongpil1/kubernetes-anotherclass-sprint2) |
| 백엔드·데이터 | Java, Spring Boot, Spring Data JPA, PostgreSQL, Flyway | [Allright 알림 서비스](https://github.com/Hyundai-Parts-Integrated-ERP/server-notification), [QuantFlow](https://github.com/hyundai-autoever-quantflow/quantflow-backend) |
| 웹·API | TypeScript, React, Vite, Supabase, Gemini API, GitHub API | [개인 포트폴리오](https://github.com/jongpil1/autoever-1st-project) |
| 모바일 | React Native, Expo, React Native Maps | [Run With](https://github.com/jongpil1/runwith) |
