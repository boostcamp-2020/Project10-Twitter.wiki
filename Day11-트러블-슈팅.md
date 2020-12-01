## FE

### styled component 오버라이드 문제 
- material ui를 이용한 컴포넌트나 대중적인 html 컴포넌트를 이용해서 스타일을 적용하면 문제가 없음
- 하지만 material ui의 컴포넌트를 이용해 우리가 새로운 컴포넌트를 생성해서 styled()를 적용하면 적용이 안되는 문제가 발생

`````js
import Button from '../../molecules/Button';

const StyledButton = styled(Button)`
  margin-top: 15px;
`;
`````
#### 위와 같이 적용시 css 가 적용을 하지 않음


### 문제 원인
- 오버라이딩을 하면서 className이 제대로된 곳에 연결이 안되는 현상이 발생

### 해결 방안

`````js
const Button: FunctionComponent<Props> = ({
  className,
  color = undefined,
  variant = undefined,
  text,
  onClick,
  icon = undefined,
  isStart = true,
  borderRadius = 15,
  width = '',
}) =>
  isStart ? (
    <MaterialButton
      className={className}
      style={{ borderRadius, width }}
      color={color}
      variant={variant}
      onClick={onClick}
      startIcon={icon}
    >
      {text}
    </MaterialButton>
  ) : (
    <MaterialButton
      style={{ borderRadius, width }}
      color={color}
      variant={variant}
      onClick={onClick}
      endIcon={icon}
    >
      {text}
    </MaterialButton>
  );

export default Button;

`;
`````
className 으로 css 를 적용하기 때문에 className을 인자로 받고 전달해줄 필요가 있다.
[공식문서 참고 부분](https://styled-components.com/docs/basics#styling-any-component)

`````js
const StyledButton = styled(Button)`
  && {
    margin-top: 15px;
  }
`;
`````

정확한 이유는 알지 못하나, class 이름으로 연결하지 못해서, 부모 class에서 찾는 방식을 선택, 잘 작동

 
### 결론
className이 연결이 안되는 것의 문제가 생겨서 적용이 안되었는데 라이브러리를 적용하다보니, 내부 작동을 몰라 정확한 원인을 진단하기가 어려운 부분이 많았다.
className으로 css가 적용될수 있도록 인자 및 속성을 연결해줌으로서 해결 할 수 었었다.


