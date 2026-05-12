# TestingLinuxandServer
TestingLinuxandServer

Verify the full structure: ls -lR /home/ec2-user/webapp/

<img width="1290" height="741" alt="Screenshot from 2026-05-11 17-28-18" src="https://github.com/user-attachments/assets/b253b74f-e743-4fb8-af40-8d13800b1c6a" />

Check the log file was updated: cat /home/ec2-user/webapp/logs/app.log

<img width="1290" height="741" alt="Screenshot from 2026-05-11 20-30-31" src="https://github.com/user-attachments/assets/d3e46e62-52b6-4f76-829d-373f7a46a420" />

Test write access (devuser1/devuser2): su - devuser1  then  echo 'test' >> /home/ec2-user/webapp/scripts/log_user.sh
Test read-only access (devuser3/devuser4): su - devuser3  then  cat /home/ec2-user/webapp/scripts/log_user.sh

<img width="1290" height="741" alt="Screenshot from 2026-05-11 20-39-45" src="https://github.com/user-attachments/assets/0970fac0-165a-4d9c-874b-424888959cfc" />
<img width="1290" height="741" alt="Screenshot from 2026-05-11 20-52-01" src="https://github.com/user-attachments/assets/99ed1925-36a9-4a3f-8fac-c7bf078bc243" />
<img width="1290" height="741" alt="Screenshot from 2026-05-11 20-53-54" src="https://github.com/user-attachments/assets/f5348b71-ce33-4df1-af2e-5603fcd295f0" />
