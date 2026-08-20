Markdown
# 🚀 GitLab Server & Runner Setup Guide (Competition VM 2)

คู่มือสรุปคำสั่งและขั้นตอนการตั้งค่า **เครื่อง 2 (GitLab Server VM)** และการใช้งานคำสั่ง Git พื้นฐานสำหรับการแข่งขัน เพื่อความรวดเร็วและแม่นยำ

---

## 🛠️ สารบัญ
1. [เช็กเครื่องและ Network](#1-เช็กเครื่องและ-network)
2. [อัปเดต Ubuntu และเครื่องมือพื้นฐาน](#2-อัปเดต-ubuntu-และเครื่องมือพื้นฐาน)
3. [การจัดการ GitLab บน VM เครื่อง 2](#3-การจัดการ-gitlab-บน-vm-เครื่อง-2)
4. [GitLab Runner](#4-gitlab-runner)
5. [ตั้งค่า SSH Port 2224 สำหรับ GitLab](#5-ตั้งค่า-ssh-port-2224-สำหรับ-gitlab)
6. [Firewall (UFW)](#6-firewall-ufw)
7. [ทดสอบ SSH และ Clone (ฝั่งเครื่องตัวเอง)](#7-ทดสอบ-ssh-และ-clone-ฝั่งเครื่องตัวเอง)
8. [Git พื้นฐานที่ต้องใช้](#8-git-พื้นฐานที่ต้องใช้)
9. [⭐ ชุดคำสั่งท่องจำด่วน (15 คำสั่งสำคัญ)](#-ชุดคำสั่งท่องจำด่วน-15-คำสั่งสำคัญ)

---

## 1. เช็กเครื่องและ Network
รันคำสั่งเหล่านี้บน **เครื่อง 2** เพื่อตรวจสอบ IP และการเชื่อมต่ออินเทอร์เน็ต:
```bash
ip addr
hostname -I
ip route
ping -c 4 8.8.8.8
2. อัปเดต Ubuntu และเครื่องมือพื้นฐาน
อัปเดตระบบและติดตั้งแพ็กเกจที่จำเป็น:

Bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl git openssh-server ca-certificates tzdata perl nano
เช็กสถานะ SSH:

Bash
sudo systemctl status ssh
หาก SSH ยังไม่ทำงาน:

Bash
sudo systemctl enable --now ssh
3. การจัดการ GitLab บน VM เครื่อง 2
คำสั่งควบคุมระบบ GitLab หลัก:

เช็กสถานะ: sudo gitlab-ctl status

ดู Log: sudo gitlab-ctl tail

รีสตาร์ทระบบ: sudo gitlab-ctl restart

ดู IP ของ GitLab: hostname -I (จากนั้นเปิดผ่านเบราว์เซอร์: http://<IP-GITLAB>)

ดูรหัสผ่าน root ครั้งแรก:

Bash
sudo cat /etc/gitlab/initial_root_password
4. GitLab Runner
ติดตั้งและตรวจสอบสถานะ GitLab Runner บนเครื่อง 2:

Bash
curl -L "[https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh](https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh)" -o script.deb.sh
sudo bash script.deb.sh

sudo apt update
sudo apt install -y gitlab-runner

# ตรวจสอบเวอร์ชันและสถานะ
gitlab-runner --version
sudo systemctl status gitlab-runner
(ควรเห็นสถานะเป็น Active: active (running))

5. ตั้งค่า SSH Port 2224 สำหรับ GitLab
หากโจทย์กำหนดให้ใช้พอร์ต SSH 2224:

ตรวจสอบพอร์ต:

Bash
sudo ss -lntp | grep 2224
หากยังไม่ได้ตั้งค่า ให้แก้ไขไฟล์คอนฟิก:

Bash
sudo nano /etc/gitlab/gitlab.rb
เพิ่มบรรทัดนี้ลงไป:

Ruby
gitlab_rails['gitlab_shell_ssh_port'] = 2224
บันทึกและรีคอนฟิก GitLab:

Bash
sudo gitlab-ctl reconfigure
6. Firewall (UFW)
เปิดพอร์ตที่จำเป็นผ่าน UFW:

Bash
sudo ufw allow 22/tcp
sudo ufw allow 2224/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status
7. ทดสอบ SSH และ Clone (ฝั่งเครื่องตัวเอง)
⚠️ หมายเหตุ: คำสั่งหมวดนี้ให้รันจาก เครื่องของคุณเอง ไม่ใช่รันบนเครื่อง 2

ทดสอบเชื่อมต่อ SSH ไปยัง GitLab:

Bash
ssh -T -p 2224 git@<IP-GITLAB>
Clone โปรเจกต์:

Bash
git clone ssh://git@<IP-GITLAB>:2224/<group>/<project>.git
8. Git พื้นฐานที่ต้องใช้
หลังจาก Clone โปรเจกต์มาที่เครื่องตัวเองแล้ว:

Bash
cd <project>
git status
git add .
git commit -m "update message"
git push
สร้าง Branch ใหม่:

Bash
git checkout -b feature-test
เปลี่ยน Branch:

Bash
git checkout main
Merge Branch:

Bash
git merge feature-test
⭐ ชุดคำสั่งท่องจำด่วน (15 คำสั่งสำคัญสำหรับเครื่อง 2)
ถ้าเวลาจำกัด ให้จำ 15 คำสั่งนี้สำหรับรันบน เครื่อง 2 ให้แม่นยำที่สุด:

ip addr

hostname -I

sudo apt update

sudo apt upgrade -y

sudo gitlab-ctl status

sudo gitlab-ctl restart

sudo gitlab-ctl tail

gitlab-runner --version

sudo systemctl status gitlab-runner

sudo ss -lntp | grep 2224

ssh -T -p 2224 git@<IP-GITLAB> (รันจากเครื่องตัวเอง)

git clone ssh://git@<IP-GITLAB>:2224/<group>/<project>.git (รันจากเครื่องตัวเอง)

git add .

git commit -m "update"

git push

💡 Tip: คำสั่งประเภท git clone, git push, และ git commit เป็นงานที่ทำจาก เครื่องตัวเอง ส่งไปหา GitLab (เครื่อง 2) ดังนั้นจึงไม่ต้องไปรันคำสั่ง Git เหล่านี้บน VM เครื่อง 2 ครับ ให้เน้นรันคำสั่ง gitlab-ctl, gitlab-runner และ systemctl บนเครื่อง 2 เท่านั้น!


4. เลื่อนลงมาด้านล่างสุด กดปุ่มเขียว **"Commit changes..."** เป็นอันเสร็จสิ้นครับ คู่มือจะแสดงผลสวยงามพร้อมใช้งานทันที มีอะไรสงสัยเพิ่มถามได้เลยนะครับ!
