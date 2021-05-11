- `.github/workflows/build.yml`

```yml
name: Java CI with Maven

on:
  pull_request:
    branches:
      - main
      - develop
      - feature/**

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      PR_URL: ${{ github.event.pull_request.comments_url }}
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    steps:
    - uses: actions/checkout@v2
    - name: Set up JDK 8
      uses: actions/setup-java@v2
      with:
        java-version: '8'
        distribution: 'adopt'
    - name: Build with Maven
      run: mvn -B package -f pom.xml
      continue-on-error: true
    - name: (Success) Add a comment on the pull request
      if: steps.build.outcome == 'success'
      run: |
        curl \
          -X POST \
          $PR_URL \
          -H 'Content-Type: application/json' \
          -H "Authorization: token $GITHUB_TOKEN" \
          -d '{ "body": "ビルド成功:tada:" }'
    - name: (Failure) Add a comment on the pull request
      if: steps.build.outcome == 'failure'
      run: |
        curl \
          -X POST \
          $PR_URL \
          -H 'Content-Type: application/json' \
          -H "Authorization: token $GITHUB_TOKEN" \
          -d '{ "body": "ビルド失敗:cry:" }' \
        && exit 1
```