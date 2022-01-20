### 네이버 지도 API 사용 하여 지도 띄우기
  - [Naver Map API v3](https://navermaps.github.io/maps.js.ncp/docs/index.html)
  - [NBP 콘솔](https://console.ncloud.com/dashboard)
  - [API document](https://zeakd.github.io/react-naver-maps/)

### 등록방법
- nbp 회원 가입
- 결제수단 등록
- [콘솔 접속](https://console.ncloud.com/naver-service/application/create)
- Application 등록 : AI·NAVER API > Application 메뉴 > Maps 선택 > 등록
- 사용할 서비스 선택 : Maps
- [x] Web Dynamic Map서비스 설명/요금안내개발 가이드
- [ ] Mobile Dynamic Map서비스 설명/요금안내개발 가이드
- [ ] Static Map서비스 설명/요금안내개발 가이드
- [ ] Directions 5서비스 설명/요금안내개발 가이드
- [ ] Directions 15서비스 설명/요금안내개발 가이드
- [x] Geocoding서비스 설명/요금안내개발 가이드
- [x] Reverse Geocoding서비스 설명/요금안내개발 가이드
- 인증정보 
  - Application 이름 :
  - Client ID(X-NCP-APIGW-API-KEY-ID) :
  - Client Secret(X-NCP-APIGW-API-KEY) :

### 리액트에서 사용하기
```javascript
npm install react-naver-maps
```

> React 화면에 띄우기
1. index.js
<App>을 <RenderAfterNavermapsLoaded >로 감싸주고 발급받은 Client Key넣어주기


```javascript
import React from "react";
import ReactDOM from "react-dom";
import App from "./App";
import * as serviceWorker from "./serviceWorker";
import { RenderAfterNavermapsLoaded } from "react-naver-maps";

ReactDOM.render(
  <React.StrictMode>
    <RenderAfterNavermapsLoaded ncpClientId={"인증키"}>
      <App />
    </RenderAfterNavermapsLoaded>
  </React.StrictMode>,
  document.getElementById("root")
);
```


2. App.js
```javascript
import React from "react";
import Home from "./view/Home";

function App() {
  return (
    <div>
      <Home />
    </div>
  );
}

export default App;
```

3. Home.js
```javascript
import React from "react";
import "./home.scss";
import NaverApiMap from "./NaverAPIMap";

function Home() {
  return (
    <div className={"outline"}>
      <div className={"container"}>
        <div className="nav"> nav bar </div>
        <h1>Map</h1>
        <NaverApiMap></NaverApiMap>
        <div className={"map"}></div>
      </div>
    </div>
  );
}

export default Home;
```

4. NaverApiMap.js
네이버 지도 컴포넌트에 기본 설정값 추가
- 참조: https://github.com/navermaps/maps.js.ncp

```javascript
import React from "react";
import { RenderAfterNavermapsLoaded, NaverMap } from "react-naver-maps";
import "./naverApiMap.scss";

export const NaverAPIMap = ({zoom,address,mapTypeId}) => {
  return (
    <RenderAfterNavermapsLoaded ncpClientId={"인증키"}
      error={<p>Maps Load Error</p>}
      loading={<p>Maps Loading...</p>}
    >
      <NaverMap
        id={"map"}
        mapDivId={"react-naver-map"} // default name
        style={{ width: '100%', height: '100vh' }} 
        defaultCenter={{ lat: 37.554722, lng: 126.970833 }}
        defaultZoom={zoom}
        mapTypeId={mapTypeId}
      />
    </RenderAfterNavermapsLoaded>
  );
};

export default NaverAPIMap;
```