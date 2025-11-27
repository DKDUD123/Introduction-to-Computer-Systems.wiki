# **"비슷한 색상인 물건의 이미지 도감 만들기" 프로젝트**


## Teachable Machine의 이미지 분류방법

###  1. 지도학습
입력 이미지와 정답(label)을 함께 학습시키는 지도학습 방식입니다.

사용자가 제공한 예시 데이터를 통해 패턴을 찾아 새로운 이미지를 분류합니다.

###  2. 데이터 라벨링
사용자는 사진을 클래스별 폴더로 나눠 업로드하며 라벨을 만듭니다.

이렇게 라벨링된 데이터가 모델이 학습할 때 정답 역할을 합니다.

###  3. TensorFlow 기반 모델
Teachable Machine의 이미지 분류 모델은 내부적으로 TensorFlow.js를 사용합니다.

학습된 모델은 웹, 앱 등에서 쉽게 불러와 실행합니다.

###  4. test
학습 후 테스트 단계에서는 새 이미지를 넣어 정확히 분류하는지 확인합니다.

테스트 결과를 보면서 데이터 부족, 라벨 문제 등을 찾아 다시 개선합니다.


# 1. 지도학습
이미지와 라벨을 동사에 압력하여 학습시켜준다. 이로인해 보조배터리의 이미지을 분석하여 구분할수 있게되었다.

<img width="532" height="156" alt="image" src="https://github.com/user-attachments/assets/b3bc1a4f-7eb3-484e-9cc7-d34afd4290c1" />



# 2. 데이터 라벨링
사진을 클래스별로 나눠 지도학습을 한다. 서로 다른 이미지폴더에 이름을 붙여 정답을 학습시킨다.

<img width="771" height="776" alt="스크린샷 2025-11-27 164612" src="https://github.com/user-attachments/assets/f1bb6b8d-d203-4776-8b8a-a7e87ec8da9e" />



# 3. TensorFlow 기반 모델
Teachable Machine에서 사용하는 모델의 사용법을 익힌다.
<img width="1556" height="832" alt="image" src="https://github.com/user-attachments/assets/c7aebac5-aeb1-4cef-ab09-4837693e5649" />

# 4. test
이미지분류가 잘되는지 확인한다.
<img width="1670" height="852" alt="스크린샷 2025-11-27 162045" src="https://github.com/user-attachments/assets/32220d25-e4df-4ba0-bed6-671e642d49ff" />

버즈을 보조배터리로 잘못 인식하는 문제가 일어났다.
문제을 파악하여 해결한다.

# 5. 문제파악 및 해결
이미지을 학습시키는 과정에서 충전기코드 면의 사진을 학습시키지않아서 보조배터리의 충전기면과 헷갈린것으로 파악했다.


<img width="331" height="412" alt="스크린샷 2025-11-27 170004" src="https://github.com/user-attachments/assets/0c9e5290-8821-4fad-b351-e7e928488cbc" />
<img width="327" height="488" alt="스크린샷 2025-11-27 170107" src="https://github.com/user-attachments/assets/d45b13b2-f686-48f5-b96a-655f6e857a34" />


버즈의 충전기 면의 사진을 학습시킨다.

<img width="722" height="606" alt="스크린샷 2025-11-27 165954" src="https://github.com/user-attachments/assets/5c39b1f3-1b10-43eb-92a9-c03380944ec1" />

# 6. FINAL TEST

이미지분류을 완벽히 하는 이미지도감 왼성!

<img width="359" height="611" alt="image" src="https://github.com/user-attachments/assets/f8347288-5ba0-4a67-9603-77ad09a26d4e" />

<img width="272" height="464" alt="스크린샷 2025-11-27 170826" src="https://github.com/user-attachments/assets/28067ba0-c70f-43c8-b1fd-0541cadc547f" />

<img width="263" height="454" alt="스크린샷 2025-11-27 170814" src="https://github.com/user-attachments/assets/41982704-0c26-4628-a86e-0e6476d4ef83" />

# 웹 링크

file:///C:/Users/wyo12/OneDrive/%EB%B0%94%ED%83%95%20%ED%99%94%EB%A9%B4/%ED%8B%B0%EC%B2%98%EB%B8%94%EB%A8%B8%EC%8B%A0.html

## 느낀점

이미지도감을 처음 만들어 실수가 있었지만 실수을 해결하는 과정이 흥미로웠습니다. 또한 검토에 대한 마음가짐이 깊어졌습니다.
그리고 데이터분석을 직접 학습시켰다는 점에서 이미지분류모델을 더 깊게 알아갈수있었습니다.
