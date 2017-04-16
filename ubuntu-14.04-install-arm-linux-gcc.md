(1)切换为root超级用户：su

(2)#tar xvzfarm-linux-gcc-4.4.3.tar.gz -C/

(3)编辑脚本：/root/.bashrc

(4)并在最后一行添加：export PATH=$PATH:/opt/FriendlyARM/toolschain/4.4.3/bin

(5)如果ubuntu是64位的，需要如下操作：

sudo apt-get install lib32z1