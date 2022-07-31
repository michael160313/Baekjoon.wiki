## 백준 코딩테스트 문제

# A,B를 입력받아 출력하는 소스 코드를 작성하라.
//백준 사이트는 이 패키지 부분이 있으면 런타임 에러가 난다.
//마찬가지로 class는 항상 Main으로 해줘야 컴파일 에러가 안난다.
`package Baekjoon; 

import java.util.Scanner;

public class AplusB { 

	public static void main(String[] args) {
		
		Scanner sc = new Scanner(System.in);
		
		int a = 0;
		int b = 0;
		
		a = sc.nextInt();
		b = sc.nextInt();
		
		System.out.println(a + b);
	}

}
`

