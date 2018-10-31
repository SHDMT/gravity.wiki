## 1.下载并安装docker

```
https://docs.docker.com/docker-for-windows/install/
```

## 2.下载代码

```
git clone https://github.com/SHDMT/gravity.git 
cd gravity
git checkout release-0.1
```

## 3.启动docker节点

#### 3.1. 获取镜像

```
docker pull shdmt/gravity   //获取镜像
docker images  //确认
```

#### 3.2.  启动镜像

```
cd docker/docker-compose
docker-compose up -d  //启动
docker ps  //确认
```



## 4.开启容器(g1-g7)的挖矿

```
docker exec g1 bash -c "gravity-cli startmining -n 1"
docker exec g2 bash -c "gravity-cli startmining -n 1"
docker exec g3 bash -c "gravity-cli startmining -n 1"
docker exec g4 bash -c "gravity-cli startmining -n 1"
docker exec g5 bash -c "gravity-cli startmining -n 1"
docker exec g6 bash -c "gravity-cli startmining -n 1"
docker exec g7 bash -c "gravity-cli startmining -n 1"
```

## 5.进入任意节点查看日志

```
docker exec -it g1 bash  //进入容器g1
logmonitor.sh //查看日志
```

## 6.设置宿主机到镜像的路由

```
route add 172.0.0.0 255.0.0.0 10.0.75.2
```

## 7.安装钱包

#### 7.1 下载钱包代码

```
git clone https://github.com/SHDMT/gwallet-GUI.git
cd gwallet-GUI
git checkout release-0.1
```

#### 7.2  安装钱包

```
待补充。。。。。
```

#### 7.3 配置本地config.yaml

 	7.3.1. 在以下目录下建立gravity文件夹

​                 C:\Users\用户名\AppData\Local\

​        7.3.2. 把gravity项目的config.yaml文件copy到gravity文件夹下



#### 7.4 启动钱包

​	

```
cd gwallet-GUI
npm start
```





## 0.其他: 

#### 	0.1 恢复有钱钱包的助记词

```
cowbell handiwork tempest puberty absurd maverick soybean recipe repay pedigree snapshot Montana offload monument flytrap combustion kickoff autopsy choking fascinate assume paragon buzzard gossamer preclude getaway offload Pandora drunken document crucial Babylon woodlark
```

#### 	0.2 删除容器

```
cd gravity/docker/docker-compose
docker-compose stop
docker-compose rm -f 
```

