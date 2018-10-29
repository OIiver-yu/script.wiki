#!/bin/bash
# 数据库热备脚本

# yum -y install http://www.percona.com/downloads/percona-release/redhat/0.1-3/percona-release-0.1-3.noarch.rpm
# yum -y install percona-xtrabackup-24


USER=gamedb
PASSWD=gamepass@gs.jibei.com

# 备份目录
BASEDIR=/back/xtrabackup/
if [ ! -d $BASEDIR ];then
	mkdir $BASEDIR
fi

TodayTime=`date +%Y%m%d`
BACKUPDIR=$TodayTime

if [ ! -d $BASEDIR$BACKUPDIR ];then
	mkdir $BASEDIR$BACKUPDIR
fi

INNOBACKUPEX=/usr/bin/innobackupex
BACKUPFILE=$TodayTime.tar.gz

LOGFILE=${BASEDIR}/log.$TodayTime

DATE=`date -d "-5 day" +%Y%m%d` 

function log(){
  echo " "
  DateTime=`date '+%Y-%m-%d %H:%M:%S'`

  echo [${DateTime}] "${1}" >> ${LOGFILE}
  echo [${DateTime}] "${1}"
  return 0
}

if [  -f /etc/my.cnf ];then
	cd $BASEDIR
	log "Found config in /etc/my.cnf"
	socket=`cat /etc/my.cnf | grep socket`
	socket1=${socket##*=}
	$INNOBACKUPEX --defaults-file=/etc/my.cnf --user=$USER --password=$PASSWD --socket=$socket1  --no-timestamp --stream=tar $BACKUPDIR  | gzip >$BACKUPFILE
	if [[ $? == 0 ]];then
		log "mysql backup succeed"
	else 
		log "mysql backup failed"
	fi
	rm -rf 	$BACKUPDIR

elif [ -f /usr/my.cnf ];then
	cd $BASEDIR
	log "Found config in /usr/my.cnf"
	socket=`cat /usr/my.cnf | grep socket`
	socket1=${socket##*=}
	$INNOBACKUPEX --defaults-file=/usr/my.cnf --user=$USER --password=$PASSWD --socket=$socket1  --no-timestamp --stream=tar $BACKUPDIR | gzip >$BACKUPFILE
	if [[ $? == 0 ]];then
		log "mysql backup succeed"
	else 
		log "mysql backup failed"
	fi
	rm -rf 	$BACKUPDIR
fi

# 泰国自动上传当天备份到ftp
# ftp -n <<EOF
# open thftp.pocketgamesol.com 12121
# user thkdyg3ds mZmUwZTYwMTQ5Y2FhOTdkYTcgIC0K
# binary 
# prompt
# mput $BACKUPFILE
# close
# bye
# !
# EOF


#删除15天前的备份文件

if [ -f $BASEDIR${DATE}.tar.gz ];then
	log "Begin to remove the backupfile before 5 days!"
	rm $BASEDIR${DATE}.tar.gz
else
	log "There is no backupfile before 5 days, do nothing!"
fi




# --apply-log选项的命令是准备在一个备份上启动mysql服务  
# innobackupex --defaults-file=/etc/my.cnf --user=gamedb --password=gamepass@gs.jibei.com --apply-log /home/support/backup/2014-09-18_16-35-12  
  
# --copy-back 选项的命令从备份目录拷贝数据,索引,日志到my.cnf文件里规定的初始位置  
# innobackupex --defaults-file=/etc/my.cnf --user=gamedb --password=gamepass@gs.jibei.com --copy-back /home/support/backup/2014-09-18_16-35-12  
  
# chown -R mysql.mysql /var/lib/mysql  //改变文件所属  
# /etc/init.d/mysqld stop  //启动mysql  
