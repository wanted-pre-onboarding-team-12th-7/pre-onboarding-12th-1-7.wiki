[문제]
<br/>
로그인 구현 과정에서, 로그인 완료시 원하는 이벤트가 실행되지 않고 리프레쉬 되는 현상
```
<form>
<button>
</form>
```

<br/><br/>
[해결]
<br/>
form안에 있는 버튼은 default type이 submit이므로, type을 기재해주지 않는다면내가 원하는 이벤트가 실행되지 않는다. 
form submit으로 refresh만 반복될 것이다. submit이벤트가 필요한게 아니라면 button type="button"을 넣자! 
```
<form>
<button type="button">
</form>
```

* 참고자료
https://www.w3schools.com/jsref/prop_pushbutton_type.asp