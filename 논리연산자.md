## 논리연산자

 <br/>

boolean 값을 대상으로 AND, OR, XOR, NOT의 논리 연산을 논리 값을 내는 연산자

 <br/>
 <br/>

### * !a : a가 true이면 false, false이면 true
### * a^b : a와 b의 XOR 연산, a와 b가 같으면 false
### * a || b : a와 b의 OR연산, a와 b 모두 false인 경우만 false
### * a && b : a와 b의 AND연산, a와 b 모두 true인 경우만 true

 <br/>

***

 <br/>

4의 배수이면서 100의 배수가 아닐 때 또는 400의 배수일 때 윤년

 <br/>

```
if(su1%4==0 && su1%100!=0 || su1%400==0) {
			System.out.println("1"); // 윤년일 때
		} else {
			System.out.println("0"); // 윤년이 아닐 때
		}

}
```

