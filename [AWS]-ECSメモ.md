- AWS CLI v2 のインストール
- `aws configure`

    ```
    $ aws configure
    AWS Access Key ID [None]: ***                                        
    AWS Secret Access Key [None]: ***
    Default region name [None]: ap-northeast-1
    Default output format [None]: json
    ```

- ECR にログイン

    ```
    $ aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin ＜アカウントID＞.dkr.ecr.ap-northeast-1.amazonaws.com
    ```
