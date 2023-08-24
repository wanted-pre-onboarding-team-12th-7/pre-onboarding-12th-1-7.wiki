이슈나 버그가 발생했던 부분은 아니지만, 코드 작성 시 어떤 warning을 마주하고 별다른 생각 없이 하라는 대로 defaultChecked를 사용했습니다만
왜 사용했는지 알고 사용하면 좋을 것 같아 공부한 김에 내용을 정리하여 위키에 작성합니다 :)


<input type="checkbox" />
<input type="radio" />
등의 checked 속성을 가진 input tag를 사용할 때
checked 값을 핸들링하기 위해 onClick 이벤트를 사용하게 되면
onChange 이벤트를 사용하거나, readOnly 속성을 주거나, defaultChecked 를 설정하라는 warning message를 만납니다.
<img width="283" alt="Screenshot 2023-08-25 at 12 33 39 AM" src="https://github.com/wanted-pre-onboarding-team-12th-7/pre-onboarding-12th-1-7/assets/52682692/b6ea345d-9bdd-4110-80cc-1ae0915b311a">


기본적으로 값 변경은 onChange 이벤트를 사용하여 checked에 상태값이 들어가야하고,
onClick 이벤트로 값을 핸들링한다면 초깃값이 없을 수 있는 경우를 방지하기 위해 warning 을 보내는 것으로 보입니다.


따라서 다음과 같이 사용하는 것이 맞습니다.
```
<input type="checkbox" checked={false} onChange={handleChange} /> (O)
<input type="checkbox" checked={false} onClick={handleClick} /> (X)
<input type="checkbox" defaultChecked={false} onClick={handleClick} /> (O)
```


+) input의 value, defaultValue 도 checked, defaultChecked 와 마찬가지입니다!


참고:
https://ko.react.dev/reference/react-dom/components/input#providing-an-initial-value-for-an-input
https://ko.react.dev/reference/react-dom/components/input#controlling-an-input-with-a-state-variable