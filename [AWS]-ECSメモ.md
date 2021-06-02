## ローカル環境でDockerイメージをECRにプッシュ

1. AWS CLI v2 のインストール

1. `aws configure`

    ```
    $ aws configure
    AWS Access Key ID [None]: ***                                        
    AWS Secret Access Key [None]: ***
    Default region name [None]: ap-northeast-1
    Default output format [None]: json
    ```

1. ECR にログイン

    ```
    $ aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin ＜アカウントID＞.dkr.ecr.ap-northeast-1.amazonaws.com
    ```

1. Dcokerイメージにタグ付け

    ```
    docker tag ＜DockerイメージID＞ ＜アカウントID＞.dkr.ecr.ap-northeast-1.amazonaws.com/＜イメージ名＞:＜タグ名＞
    ```

1. ECRレジストリを作成

    ```
    aws ecr create-repository --repository-name ＜イメージ名＞ --region ap-northeast-1
    ```

1. プッシュ実行

    ```
    $ docker push ＜アカウントID＞.dkr.ecr.ap-northeast-1.amazonaws.com/＜イメージ名＞:＜タグ名＞
    ```
