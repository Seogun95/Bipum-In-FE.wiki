

1) **`Organization` 레포를 개인 레포에 `Fork` 한다.**
2) **`vscode`의 루트경로에 `build.sh` 를 추가하고 아래 코드 [team-repo-name] 에 `Organization` 레포 이름을 추가한다.**

```sh
#!/bin/sh
cd ../
mkdir output
cp -R ./[team-repo-name]/* ./output
cp -R ./output ./[team-repo-name]/
```

3) **시크릿 키를 생성**
- 개인 계정 ➜ settings ➜ Developer settings ➜ Personal access tokens ➜ Tokens(classic) ➜ 새로운 토큰 생성 ➜ 아래 양식에 맞춰 토큰 생성

![FyaESX8](https://user-images.githubusercontent.com/76584961/235392210-cbcd36ee-bec2-48c2-be42-16755a2d2c67.png)
![NPCfL7j](https://user-images.githubusercontent.com/76584961/235392212-fe790f80-1e57-4a5a-a418-739524e608ed.png)
![BKOtwIe](https://user-images.githubusercontent.com/76584961/235392204-cd8b7b6f-3e51-40f3-9b85-8a148e6b074a.png)

4) **시크릿키 복사**
5) **`Organization` 팀 레포 ➜ settings ➜ Secrets and variables ➜ New repository secret ➜
   `TEN_SECRET_TOKEN`,  `TEN_SECRET_EMAIL` 두 가지의 actions secrets를 생성하고 TOKEN 쪽에는 생성했던 시크릿키를 넣어 Add secret 를 해준다. EMAIL 쪽에는 본인 깃허브 계정 이메일을 넣어준다.**

![ilTqLM9](https://user-images.githubusercontent.com/76584961/235392758-b9437b8f-659a-4f8c-bf44-ef60700487c6.png)
![0pt5ld2](https://user-images.githubusercontent.com/76584961/235392760-ae56e7be-a70c-4ce1-b86d-dcc7181a72f9.png)


6) **팀 레포 ➜ Actions ➜ set up a workflow yourself**
   
![EAOISHH](https://user-images.githubusercontent.com/76584961/235392784-3f6e56e3-ba70-461c-8a64-d56cc1fcda01.png)



7) **yml 파일을 생성할 수 있다. 생성된 yml 파일은 아래 경로에 저장된다.**

경로: `/.github/workflows/[title].yml`

아래`destination-github-username`과 `destination-repository-name`에 개인 레포 소유자의 username과 repo 이름을 적어준다.

`API_TOKEN_GITHUB`과 `user-email`에 팀 레포 설정에서 등록한 시크릿 변수 이름을 적어준다.

```bash
name: git push into another repo to deploy to vercel

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    container: pandoc/latex
    steps:
      - uses: actions/checkout@v2
      - name: Install mustache (to update the date)
        run: apk add ruby && gem install mustache
      - name: creates output
        run: sh ./build.sh
      - name: Pushes to another repository
        id: push_directory
        uses: cpina/github-action-push-to-another-repository@main
        env:
          API_TOKEN_GITHUB: ${{ secrets.토큰시크릿키네임 }}
        with:
          source-directory: 'output'
          destination-github-username: [your-repo-github-username]
          destination-repository-name: [your-repo-name]
          user-email: ${{ secrets.이메일시크릿키네임 }}
          commit-message: ${{ github.event.commits[0].message }}
          target-branch: main
      - name: Test get variable exported by push-to-another-repository
        run: echo $DESTINATION_CLONED_DIRECTORY
```

8) **All workflows를 확인해보면 성공적으로 연결된것을 확인해 볼수 있다.**

![sLDqX6C](https://user-images.githubusercontent.com/76584961/235392801-b1f1b50b-2927-4307-bde7-9082781632de.png)


9) **개인레포에 포크한 organization 레포를 vercel에 연결 하면 끝**