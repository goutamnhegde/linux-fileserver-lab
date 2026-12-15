# Project overview

Manual condifguration of the RHEL file server covering boot recovery, networking, user/group administartion,special permissions, ACL, links and tar archive implementation
 
# Repository contents
'/output' -- Saved repository output of each phases

This Project has 4 phases

1. Root password breaking, creating the file server, changing the hostname, changing the ip address



    1  shutdown 0
    2  ls
    3  pwd
    4  mkdir sample
    5  cd sample/
    6  git init
    7  cd -
    8  cd ~
    9  pwd
   10  mkdir -p linux-fileserver-lab/{config,outputs}
   11  cd linux-fileserver-lab/
   12  ls
   13  git init
   14  ls
   15  ls -lia
   16  nmcli d
   17  vim /etc/sysconfig/network-scripts/ifcfg-enp0s3
   18  systemctl restart network
   19  ip addr
   20  hostnamectl set-hostname server-1
   21  hostnamectl
   22  hostname
   23  ip addr show enp0s3
   24  hostnamectl > /outputs/phase1.txt
   25  hostnamectl > outputs/phase1.txt
   26  ip addr show enp0s3 >> outputs/phase1.txt
   27  cd outputs/
   28  ls
   29  nano phase1.txt
   30  clear
2. Adding new users and creating new groups and setting password aging policies for all users, changing umask, adding sgid, adding ACL permissions

   31  groupadd sales engineering
   32  groupadd sales
   33  groupadd engineering
   34  gpasswd -M ramesh,suresh sales
   35  adduser ramesh
   36  adduser suresh ganesh neha
   37  useradd suresh ganesh neha
   38  for user in ramesh,ganesh,neha do adduser '$user'
   39  adduser ganesh
   40  adduser suresh
   41  adduser neha
   42  gpasswd -M ramesh,suresh sales
   43  gpasswd -M ganesh,neha engineering
   44  useradd akash
   45  usermod -aG sales,engineering akash
   46  chage -l ramesh
   47  passwd -S ramesh
   48  passwd -S ghegde
   49  passwd ramesh
   50  chage ramesh
   51  passwd suresh
   52  passwd ganesh
   53  passwd neha
   54  passwd akash
   55   chage -d 0 -m 0 -M 365 -E 1 -I 15 -W 7 suresh
   56  passwd -e suresh
   57  passwd -s suresh
   58  passwd -S suresh
   59  chage -l suresh
   60  chage -E -1 suresh
   61  chage -l suresh
   62  passwd -S suresh
   63  passwd suresh
   64  chage -l suresh
   65   chage -d 0 -m 0 -M 365 -E 1 -I 15 -W 7 ganesh
   66  chage -l ganesh
   67   chage -d 0 -m 0 -M 365 -E 1 -I 15 -W 7 neha
   68  chage -l ramesh
   69   chage -d 0 -m 0 -M 365 -E 1 -I 15 -W 7 ramesh
   70   chage -d 0 -m 0 -M 365 -E 1 -I 15 -W 7 akash
   71  hsitory
   72  cd ..
   73  ls
   74  cd /etc/profile
   75  cd /etc
   76  ls
   77  cd profile.d
   78  ls
   79  cd ..
   80  cd profile.d/
   81  grep -n /etc/bashrc /etc/profile.d
   82  grep -n umask /etc/bashrc /etc/profile.d
   83  su ramesh
   84  ls
   85  cd linux-fileserver-lab/
   86  ls
   87  vi .bashrc
   88  cd -
   89  find . '.bashrc'
   90  grep -n 'umask' .bashrc
   91  grep -n "umask" .bashrc
   92  vi .bashrc
   93  cd linux-fileserver-lab/
   94  mkdir -p departments/{sales,engineering}
   95  ls
   96  chmod 2774 ./departments/
   97  cd departments/
   98  ls
   99  ls -l
  100  cd sales
  101  mkdir quarter sales
  102  ls -l
  103  cd ~
  104  vi .bashrc
  105  source .bashrc
  106  cd linux-fileserver-lab/
  107  ls
  108  cd departments/
  109  getfacl sales
  110  cd ..
  111  cd outputs
  112  ls
  113  cd ..
  114  cd departments/
  115  getfacl sales >> ../outputs/phase2.txt
  116  chage -l ramesh >> ../outputs/phase2.txt


3. Creating hardlink and softlinks for backup and easy aceess respectively

  117  touch /etc/sample.config
  118  ln /etc/sample.config /root/samplebackup
  119  ln -s /etc/sample.config /root/softsample
  120  cat >> /etc/sampleconfig
  121  ls -lia /etc/sample.comfig /root/samplebackup /root/softsample >> ../outputs/phase4.txt
  122  ls -lia /etc/sample.config /root/samplebackup /root/softsample >> ../outputs/phase4.txt

4. Creating archives using tar and saving in separate folder

  123  cd sales
  124  nano sales.txt
  125  cd ../engineering
  126  nano architecture.txt
  127  mkdir -p ../backups
  128  cd ../sales
  129  ls
  130  tar -czvft ../backups/sales.tar.gz ./sales.txt
  131  status tar
  132  tar --version
  133  tar -czvft ../backups/sales.tar.gz ./sales.txt
  134* tar -czvf ../backups/engineering.tar.gz ./sales.txt
  135  tar -t
  136  tar -t ../backups/sales.tar.gz
  137  cd ..
  138  cd engineering
  139  ls
  140  tar -czvf ../backups/engine.tar.gz ./architecture.txt 
  141  tar -tzvf ../backups/engine.tar.gz
  142  tar -tzvf ../backups/engine.tar.gz >> ../../outputs/phase4.txt
  143  tar -tzvf ../backups/sales.tar.gz >> ../../outputs/phase4.txt
  144  cd ..
  145  ls
  146  nano README.md
  147  history 50
  148  history
  149  ls
  
