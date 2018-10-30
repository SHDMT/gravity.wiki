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

