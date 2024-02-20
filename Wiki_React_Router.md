# ReactRouterの基本
+ `$ npm install react-router-dom --save`
+ `$ npm install --save-dev @types/react-router-dom`

## 参考
+
+

## 使い方

```
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  useNavigator // Redirect
} from "react-router-dom";

<React.Fragment>
  <BrowserRouter>
    <Routes>
      <Route path="..." element={ <MyComponent /> } />
      <Route path="..." element={ <MyCom2 myprop={props} /> }/>
    </Routes>
  </BrowserRouter>
</React.Fragment>

```
