*rebase를 사용하면 merge 충돌도 사전에 잡을 수 있음

1. dev 브랜치에 update project 혹은 pull 진행 (만약 fork 했다면 sync fork 필요)<br>
![image](https://user-images.githubusercontent.com/51091854/218300208-a64040a2-e123-40db-ab0c-61594e0fc105.png) or
![image](https://user-images.githubusercontent.com/51091854/218300192-5cea5093-ea34-4ec6-aaab-e1ca617f0d8f.png)



2. 현재 개발중인 브랜치에서 dev 브랜치로 rebase 진행 <br>
![image](https://user-images.githubusercontent.com/51091854/218300239-2039101e-5195-4724-b9c5-6232c7777970.png) > 
![image](https://user-images.githubusercontent.com/51091854/218300243-a3e68507-aa31-41c3-ae9a-f1e37faa0bcd.png)

3. 인텔리제이 하단에 git > log > 브랜치 그래프 확인 후 다른사람이 한 commit 로그가 밑에 예쁘게 정리되었다면 push 진행 <br>
![image](https://user-images.githubusercontent.com/51091854/218300285-4c261596-8a52-4566-8e2b-37a038bf94ba.png)

