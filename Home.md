InvokeLambdaWithURL 관련 문서
- https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html
- AWS_IAM으로 URL로 Lambda call하는 것을 제약한다면, 구성>권한>리소스기반정책>권한추가>함수URL>보안주체에 IAM ARN을 기입하면 됨.
- AWS_IAM인 경우 SigV4로 HTTP를 sign해야 함 (https://docs.aws.amazon.com/lambda/latest/dg/urls-invocation.html)