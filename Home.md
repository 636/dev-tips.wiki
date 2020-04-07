## how to install kube-ps1  
```bash
cd ~
wget https://github.com/jonmosco/kube-ps1/archive/v0.7.0.zip -O kube-ps1.zip
unzip kube-ps1.zip
mv kube-ps1 ./.kube-ps1
chmod +x ./.kube-ps1/kube-ps1.sh
cat <<FOE>> ~/.bashrc
source ~/.kube-ps1/kube-ps1.sh
PS1='[\u@\h \W $(kube_ps1)]\$ '
FOE
exec $SHELL
```