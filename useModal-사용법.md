## 0. 개요

### 커스텀 훅 생성 이유
- 사용자 feed를 선택하면 보이는 모달 작업을 하다 사용 편의와 혹시 모를 확장성을 위해 생성했습니다.


### 이용하기 좋은 조건
- modal을 만들어야 할 때

### 미리보기
![4 2 1 피드 상세보기](https://user-images.githubusercontent.com/87933367/230896216-e4efed94-4e74-4043-a40f-affb95e3a6dd.png)


## 1. 사용하기
1. components/common/Modal/원하는 모달 폴더 생성
2. modals.ts에서 export해줍니다
3. constants/modal.ts에 추가해주면
  ```
const MODAL_LIST = {
  SOCIAL_FEED_DETAIL: 'SocialFeedModal',
  원하는_모달_이름: '원하는모달이름',
} as const;

export default MODAL_LIST;

  ```
4. 모달이 열리길 원하는 위치에서 useModal.show({key: 새로운 이름의 모달})로 전달
  ```
  const modal = useModal();

  const onModalOpen = () => {
    modal.show({ key: MODAL_LIST.SOCIAL_FEED_DETAIL });
  };
  ```


## 2. 변경이 필요할 때

1. 닫기 버튼을 추가하고 싶을 때 => components/Modals/원하는 모달 폴더 내부에서 닫기 버튼을 만들고 
  ```
const modal = useModal();

const onModalClose = () => {
  modal. Hide()
}
  ```

