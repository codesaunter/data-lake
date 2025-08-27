#### Install miniconda in all VMs
download: https://www.anaconda.com/download/success
Chose `64-Bit (AWS Graviton2 / ARM64) Installer`

unload `Miniconda3-latest-Linux-aarch64.sh` to `CentOS9-1:/export/software/`
```
./Miniconda3-latest-Linux-aarch64.sh
press enter
press space
yes
/export/servers/miniconda
yes
```

Enter conda base environment:
```
sudo su -
```
![base](../images/spark/base.png)

Edit conda source:
```
vim ~/.condarc
```
```
channels:
  - defaults
show_channel_urls: true
default_channels:
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/r
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/msys2
custom_channels:
  conda-forge: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  msys2: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  bioconda: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  menpo: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
  simpleitk: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud
```

Create conda environment named `pyspark`:
```
conda create -n pyspark python=3.12
```
To activate this environment, use:
```
conda activate pyspark
```
To deactivate an active environment, use:
```
conda deactivate
```

#### Configuration of the environment
Enter `pyspark`: `conda activate pyspark`

```
vi /etc/profile

export JAVA_HOME=/export/servers/jdk1.8
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar

export HADOOP_HOME=/export/servers/hadoop-3.4.0
export SPARK_HOME=/export/servers/spark
export PYSPARK_PYTHON=/export/servers/miniconda/envs/pyspark/bin/python3.12
export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop

export PATH=$PATH:$JAVA_HOME/bin:$HADOOP_HOME/bin:$HADOOP_HOME/sbin


source /etc/profile
```

```
vi ~/.bashrc

export JAVA_HOME=/export/servers/jdk1.8
export PYSPARK_PYTHON=/export/servers/miniconda/envs/pyspark/bin/python3.12


source ~/.bashrc
```

