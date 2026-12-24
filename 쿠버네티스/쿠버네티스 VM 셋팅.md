# 쿠버네티스 VM 셋팅

![[쿠버네티스 VM 셋팅.png]]

위와 같은 상황에서 로컬 PC에서 쿠버네티스 CLI를 실행했을 때 인증서 에러가 나면 이렇게 조치합니다.

---

## 인증서 재발급 절차

### 1. 기존 인증서 백업

```bash
sudo mkdir -p /etc/kubernetes/pki/backup
sudo cp /etc/kubernetes/pki/apiserver.{crt,key} /etc/kubernetes/pki/backup/
```

### 2. 기존 인증서 삭제

```bash
sudo rm /etc/kubernetes/pki/apiserver.crt /etc/kubernetes/pki/apiserver.key
```

### 3. 신규 인증서 생성

```bash
sudo kubeadm init phase certs apiserver \
  --apiserver-advertise-address=192.168.50.30 \
  --apiserver-cert-extra-sans=192.168.31.64,10.0.2.15
```

- `--apiserver-advertise-address=192.168.50.30` : 현재 쿠버네티스가 설치되어 있는 주소
- `--apiserver-cert-extra-sans=192.168.31.64,10.0.2.15` : 접근이 가능한 IP 주소 설정

### 4. 쿠버네티스 재기동

```bash
sudo systemctl restart kubelet
```

---

## 로컬 스토리지 생성

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
```
