# SSL 인증서 설치 및 https 적용

- 참고 [https://velog.io/@boo105/SpringBoot%EC%97%90-SSL-%EC%9D%B8%EC%A6%9D%EC%84%9C%EB%A5%BC-%EC%A0%81%EC%9A%A9%ED%95%B4%EB%B3%B4%EC%9E%90](https://velog.io/@boo105/SpringBoot%EC%97%90-SSL-%EC%9D%B8%EC%A6%9D%EC%84%9C%EB%A5%BC-%EC%A0%81%EC%9A%A9%ED%95%B4%EB%B3%B4%EC%9E%90)

### 인증서 89일마다 자동갱신

- ec2 접속 후 
```bash
sudo su - 
```
```bash
crontab -e
0 12 */89 * * sudo certbot renew --dry-run >> /home/ec2-user/log/crontab.log 2>&1
```

### api gateway 실행 스크립트에 keystore 위치 및 비밀번호 설정

/etc/letsencrypt/live/api.134.works 에 있던 keystore파일을 스프링부트가 못읽어서

게이트웨이 deploy하는 경로로 복사해서 권한 부여했음

게이트웨이 jar는 8443 포트로 하고 ec2에서 443 -> 8443을 포트포워딩하였음.

```sh
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j REDIRECT --to-port 8443
```