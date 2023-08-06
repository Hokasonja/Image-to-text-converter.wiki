### 결론
Image 라이브러리를 통해 2차원 RGBA 데이터를 얻을 수 있다.
*RGBA
```
RGBA는 컬러 이미지를 표현하는 방식 중 하나로, 빨간색 (Red), 초록색 (Green), 파란색 (Blue), 그리고 알파 채널 (Alpha)의 네 가지 색상 정보를 사용하여 이미지를 표현합니다. 이 네 가지 색상 정보를 결합하여 이미지의 각 픽셀의 색상을 나타냅니다.
```

### 예상 플로우

![제목 없는 다이어그램 drawio](https://github.com/Hokasonja/Image-to-text-converter/assets/42242359/800d2944-dd85-4038-b742-34b2e29ceb53)


예시 
```go
	f, err := os.Open(imageFilename)
	if err != nil {
		return nil, err
	}

	img, _, err := image.Decode(f)
	if err != nil {
		return nil, err
	}
```

### image2ascii 패키지 참고
- 특정 문자별로 컬러를 맵핑해주고있음
https://github.com/qeesung/image2ascii/tree/master


### 공식 문서
https://pkg.go.dev/image

### 참고
https://goodmorningcody.wordpress.com/2018/03/18/golang%EC%9D%98-image-%ED%8C%A8%ED%82%A4%EC%A7%80/