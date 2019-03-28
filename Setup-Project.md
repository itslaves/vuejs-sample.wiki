# VueJS 샘플 구축 과정

[@vue/cli 문서 참고](https://cli.vuejs.org/guide/)

## Vue 커맨드라인 설치

vue에서 제공하는 cli 툴을 설치해야 한다. 

```bash
npm install -g @vue/cli
```

## 프로젝트 생성 및 플러그인 설치

먼저, Vue 에서 베타 기능으로 브라우저 상에서 프로젝트를 생성하거나 관리할 수 있는 기능을 사용하는 것도 가능

```
vue ui
```

추가적으로 커맨드라인을 통해 프로젝트를 셋업하는 방법도 정리

1. cli 를 통해서 프로젝트를 생성한다.

```bash
vue create vuejs-sample
```

2. 사용할 플러그인을 설치한다. 

```bash
vue add @vue/eslint # eslint 플러그인 설치
vue add @vue/pwa # PWA 을 위한 플러그인 설치
vue add router # 화면 라우팅을 위한 플러그인 설치
vue add vuex # 상태 관리 패턴을 사용할 수 있는 플러그인 (Redux 와 유사한 개념 같음)
```

3. Material 라이브러리를 설치한다.

```bash
vue add vuetify
```