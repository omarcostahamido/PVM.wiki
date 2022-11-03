With this setup, you can ssh your Pi anywhere with VS Code.

## Step1: Install SSH tools in VS Code
![vscodessh](https://user-images.githubusercontent.com/37838032/199812447-e8cc0da1-7106-4b12-9748-6ed5e79bf6a8.png)
## Step2: Get Raspberry Pi IP
![ifconfig](https://user-images.githubusercontent.com/37838032/199812550-c1f7abaa-1f83-4f93-91b0-b6ebc320bf3e.png)
## Step3: Local SSH with VS Code
Click the left-down button.
![Untitled](https://user-images.githubusercontent.com/37838032/199812663-fe7ef516-c18c-4161-8f84-01c1c109c536.png)
![Untitled](https://user-images.githubusercontent.com/37838032/199812698-47c1fbe3-204e-4030-8820-827f25399aef.png)
![Untitled](https://user-images.githubusercontent.com/37838032/199812734-763d4be9-843f-4de0-9649-2cfd1b067f6f.png)
![Untitled](https://user-images.githubusercontent.com/37838032/199812783-0cf76d95-f84c-4904-a3c0-55837bdd9a0c.png)
Press enter and input your password(default: raspberry)
## Step4: Outside SSH into your home Raspberry pi
```curl -L https://www.cpolar.com/static/downloads/install-release-cpolar.sh | sudo bash
cpolar version
cpolar authtoken xxxxxxxxxxxx
# start with cpolar
sudo systemctl enable cpolar
sudo systemctl start cpolar
sudo systemctl status cpolar

ssh pi@1.tcp.vip.cpolar.cn -p <port number>
```
Please see the detail [here](https://blog.csdn.net/probezy/article/details/118483908).
## Step5: Install Git Graph
![Untitled](https://user-images.githubusercontent.com/37838032/199813084-ead97cc6-12d1-45e1-af2a-17a0e1d01c8d.png)
