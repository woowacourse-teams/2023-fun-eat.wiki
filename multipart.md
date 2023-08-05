# multipart

‘펀잇’에는 편의점 음식을 먹고 리뷰를 작성할 수 있는 폼이 있다.

사용자는 리뷰에 사진, 별점, 태그, 리뷰 내용, 재구매 의사를 남길 수 있다.

<br/>

이 과정에서 이미지 파일을 서버로 보낼 때 **문제**가 생긴다.

어떤 문제가 생기는지 알아보자.

<br/>

## 📁 File Upload

이미지는 File 형태이다.

```jsx
<input ref={inputRef} type="file" accept="image/*" onChange={handle} />
```
<br/>

보통 위의 형식처럼 input type을 file로 주면 파일 업로드를 할 수 있다.

이렇게 file을 서버로 전송하면 해당 file 데이터를 `multipart/form-data`형태로 받게 된다.

우리가 생각하는 ‘파일이름.확장자’ 형식이 아닌 **이진 데이터 형식**으로 받는다.

<br/>

## 📚 FormData

이제 File 형태의 이미지와 내용을 한 번에 서버로 보내보자.

이때, **formData 객체**를 통해 보낼 수 있다.

<br/>

formData란 form 데이터를 **동적으로 생성하고 전송**할 수 있는 **객체**이다.

append()를 사용해 내용을 key와 value 형식으로 보낼 수 있다.

<br/>

```jsx
formData.append('image', reviewImageFile, reviewImageFile.name);
```

<br/>

이 formData를 사용해 데이터를 `multipart/form-data` 형식으로 보낼 수 있다.

<br/>

## 🧑‍🦲 Content-type: multipart/form-data

form에 내용을 모두 작성하고 제출을 눌러보자.

작성한 데이터들은 Body에 넣어 HTTP Request로 서버에 전송된다.

<br/>

이때, Body의 타입을 명시하는 것이 **Content-type Headers**이다.

기본적으로 form을 전송하면 Content-type은 `application/x-www-form-urlencoded` 이다.

<br/>

그런데 우리는 이미지를 내용과 함께 전송해야 한다.

이미지는 file 형태이고, 내용은 json 형태로 둘의 Content-type이 다르다.

다른 종류의 데이터를 **하나**의 HTTP Request Body에 넣어야 한다면 어떻게 구분할 수 있을까?

<br/>

이때, **multipart** 타입을 통해 해결할 수 있다.

multipart란 다양한 형태의 콘텐츠를 **함께 전송**할 때 사용하는 방법이다.

<br/>

그럼, Content-type을 `multipart/form-data`로 지정하면 될까?

<br/>

## ****🚨**** 에러 발생

웁스. 아니다.

<img width="584" alt="스크린샷 2023-08-06 오전 3 05 35" src="https://github.com/woowacourse-teams/2023-fun-eat/assets/80464961/a40b9519-a2aa-43d5-992d-f54921d2b8ac">

<br/>
<br/>

위와 같은 오류가 발생한다.

<br/>

왜 이런 오류가 발생할까?

기본적으로 formData에 파일이 있을 경우 브라우저는 자동으로 boundary를 붙여준다.

<br/>

<img width="418" alt="스크린샷 2023-08-03 오후 4 40 32" src="https://github.com/woowacourse-teams/2023-fun-eat/assets/80464961/6921efb7-efe6-4e68-aba4-dd6d721a0a53">

<br/>
<br/>

그런데 Content-type을 설정해 주면 이게 Override 되어 boundary가 사라지게 된다.

그래서 위와 같은 오류가 발생하게 된 것이다.

<br/>

그렇다면 Content-type을 안 적으면 해결될까?

<br/>

## ****🚨**** 에러 발생2

웁스. 아니다.

<br/>

<img width="813" alt="스크린샷 2023-08-06 오전 3 05 46" src="https://github.com/woowacourse-teams/2023-fun-eat/assets/80464961/384b81d6-5b90-4733-8a60-dff22420e808">

<br/>
<br/>

이젠 이런 오류가 발생한다.

<br/>

왜 이런 오류가 발생할까?

<br/>

formData를 전송할 때, 이미지 이외의 내용은 JSON.stringify 처리를 했다.

```jsx
const 내용 = {
      rating,
      tagIds,
      content,
      rebuy,
    };

const 내용json변환 = JSON.stringify(내용);
```

<br/>

서버에 데이터를 보낼 때, 데이터는 문자열 형태여야 하기에 객체를 문자열로 인코딩 한 후 전송해야 한다.

따라서 `JSON.stringify()` 를 사용하여 객체를 JSON 문자열로 변환했다.

<br/>

여기서 json 데이터를 `application/json` 타입으로 명시해 주지 않아 `octet-stream`(8비트 단위의 이진 데이터)으로 인식하게 된 것이다.

<br/>

이는 'Blob(Binary Large Object)'을 통해 해결할 수 있다.

Blob은 이름 그대로 바이너리 형태로 큰 객체를 저장할 수 있다.

아까 `JSON.stringify()`한 JSON 문자열을 Blob 처리해 보자.

<br/>

```jsx
const jsonBlob = new Blob([내용json변환], { type: 'application/json' });
```

<br/>

Blob 처리를 하면 JSON 문자열을 이진 데이터로 변환해 준다.

type에 `application/json` 을 명시하여 데이터가 JSON 유형임을 알려준다.

<br/>

이렇게 Blob 처리된 내용을 formData에 넣어준다.

<br/>

```jsx
formData.append('reviewRequest', jsonBlob);
```

<br/>

그리고 body에 formData를 실어 POST로 보내면

<br/>

```jsx
const response = await fetch(url, {
        method: 'POST',
        body: formData,
        credentials: 'include',
      });
```

<br/>

<img width="583" alt="스크린샷 2023-08-06 오전 3 06 28" src="https://github.com/woowacourse-teams/2023-fun-eat/assets/80464961/8f23c34a-cca8-4e19-81af-9b74ee30c4d0">

<br/>
<br/>

**작성 성공!!!**