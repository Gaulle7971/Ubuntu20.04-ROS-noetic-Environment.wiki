Welcome to the Ubuntu20.04-ROS-noetic-Environment wiki!
# 1.安装步骤
【1】下载镜像：
	https://releases.ubuntu.com/20.04.6/

【2】下载ISO解析软件，做启动盘：
	https://blog.csdn.net/qq_41833455/article/details/117882535?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522168450224916800213081177%2522%252C%2522scm%2522%253A%252220140713.130102334.pc%255Fall.%2522%257D&request_id=168450224916800213081177&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~first_rank_ecpm_v1~rank_v31_ecpm-6-117882535-null-null.142^v87^control_2,239^v2^insert_chatgpt&utm_term=ubuntu%E5%8D%95%E7%B3%BB%E7%BB%9F&spm=1018.2226.3001.4187

【3】进入BIOS；ThinkCentre按F1;常规F2；或F10

【4】配置系统分盘：
	https://blog.csdn.net/qq_41833455/article/details/117882535
	**注意：/根目录要给最多1T+（装环境）；/home用户自己用，100G-200G即可；启动盘选择efi分区；efi 2G;swap5G；其他按照教程**
# 2.配置

【5】换源：软件更新里选择中科大源；
	sudo apt update
	sudo apt upgrade

【6】网卡：Tplink801wlan；
	插入之后：lsusb，看型号，0bda:b711找对应驱动：
	https://blog.csdn.net/chengxuyuan99/article/details/117226445
	**注意：安装过程中git可能响应过慢：sudo gedit /etc/hosts
	https://blog.csdn.net/qq_39606853/article/details/121329451?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522168458029416800182788432%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=168458029416800182788432&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-4-121329451-null-null.142^v87^control_2,239^v2^insert_chatgpt&utm_term=git%E5%A4%AA%E6%85%A2&spm=1018.2226.3001.4187
	加入
	192.30.253.113  github.com
	151.101.185.194 github.global.ssl.fastly.net
	192.30.253.120  codeload.github.com**
# 3. ROS环境测试

【7】后续配置ROS，ubuntu2004对应noetic版本；1804对应melodic版本
	https://blog.csdn.net/qq_44339029/article/details/120579608?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522168456383016800182733393%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=168456383016800182733393&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~top_positive~default-1-120579608-null-null.142^v87^control_2,239^v2^insert_chatgpt&utm_term=ubuntu20.04%E5%AE%89%E8%A3%85ros&spm=1018.2226.3001.4187
        
        其中rosdep update采用本地下载包的方式：
	https://blog.csdn.net/qq_31329259/article/details/121269507
	
    roscore
	rosrun turtlesim turtlesim_node
	rosrun turtlesim tutle_tel
