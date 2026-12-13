# install amazon-efs-utils and nfs client
sudo apt update
sudo apt install -y git pkg-config unzip nfs-common
# amazon-efs-utils available via apt in Amazon repos; if not available, you can install from source:
git clone https://github.com/aws/efs-utils
cd efs-utils
./build-deb.sh  # creates .deb
sudo dpkg -i build/amazon-efs-utils*deb

# create mount dir
sudo mkdir -p /mnt/efs/mysql-data
sudo chown ubuntu:ubuntu /mnt/efs/mysql-data   # or appropriate user

# mount once (replace fs-... and region)
sudo mount -t efs -o tls fs-0123456789abcdef0:/ /mnt/efs/mysql-data
# or using DNS name (older format):
# sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 fs-0123456789abcdef0.efs.us-east-1.amazonaws.com:/ /mnt/efs/mysql-data

# to mount automatically on reboot, add to /etc/fstab:
echo "fs-0123456789abcdef0:/ /mnt/efs/mysql-data efs defaults,_netdev 0 0" | sudo tee -a /etc/fstab
