## 基础(1) 处理机调度 — `01-scheduler/`

### 运行方式

```bash
cd ~/os-coursework-2026/01-scheduler
make
./scheduler -f cases/case1.txt -a all       # 批量运行全部算法
./scheduler -f cases/case2.txt -a all -q 4  # 用例2, RR时间片=4
./scheduler                                  # 交互菜单模式
```


## 基础(2) 内存管理 — `02-memory/`

### 2a. 动态分区分配 `02-memory/partition/`

```bash
cd ~/os-coursework-2026/02-memory/partition
make
./partition -a ff -f cases/case1.txt        # 首次适应
./partition -a bf -f cases/case1.txt        # 最佳适应
./partition -a wf -f cases/case1.txt        # 最坏适应
./partition -a ff -f cases/case2.txt        # 含紧凑(compact)的用例
./partition                                  # 交互模式
```


### 2b. 页面置换 `02-memory/paging/`

```bash
cd ~/os-coursework-2026/02-memory/paging
make
./paging -f cases/case1.txt -n 3             # 帧数=3, 三种算法对比
./paging -f cases/case1.txt -n 4             # 帧数=4, 观察 Belady 异常
./paging -r "1 2 3 4 1 2 5 1 2 3 4 5" -n 3  # 自定义引用串
```



## 基础(3) 进程同步 — `03-sync/`

```bash
cd ~/os-coursework-2026/03-sync
make
# 生产者-消费者: 4 生产者, 3 消费者, 缓冲=10, 每线程 15 个
./producer_consumer 4 3 10 15

# 读者-写者 (读者优先): 3 reader, 2 writer, 各运行 5 轮
./reader_writer rp 3 2 5

# 读者-写者 (写者优先)
./reader_writer wp 3 2 5

# 哲学家就餐: 5 个哲学家, 各吃 3 轮
./dining_philosophers 5 3
```


## 基础(4) 文件系统 — `04-filesystem/`

```bash
cd ~/os-coursework-2026/04-filesystem
make
./filesystem -f cases/test_script.txt        # 批量运行测试脚本
./filesystem                                  # 交互 shell 模式
```

### 交互模式建议操作序列
```
mkdir /home
mkdir /usr
create /home/test.txt
write /home/test.txt Hello_World_2026
cat /home/test.txt
ls /
ls /home
df
rm /home/test.txt
df
```



## 扩展(1) Linux 内核 — `ext1-kernel/`

> **重要**: 操作前务必在 VMware 中拍摄快照 `pre-kernel-dev`！

```bash
cd ~/os-coursework-2026/ext1-kernel
make all
sudo ./load.sh                                # 等价于 make load
```

### 测试命令
```bash
# 写入数据
echo "Hello from OS Lab 2026!" | sudo tee /dev/oslab_chrdev
echo "ABCDEFGHIJ" | sudo tee /dev/oslab_chrdev

# 读取数据
sudo cat /dev/oslab_chrdev

# 查看统计
cat /proc/oslab_info

# 卸载
sudo ./unload.sh                               # 等价于 make unload
```



## 扩展(2) 调度与性能 — `ext2-sched-perf/`

### MLFQ / CFS 模拟器

```bash
cd ~/os-coursework-2026/ext2-sched-perf
make
./mlfq_cfs -f cases/mlfq_case.txt -a all     # MLFQ + CFS 对比
./mlfq_cfs -f cases/mlfq_case.txt -a mlfq    # 仅 MLFQ
```

### 实时调度 Demo (需要 root)

```bash
sudo ./realtime_demo fifo 4                    # SCHED_FIFO, 4 线程
sudo ./realtime_demo rr 3                      # SCHED_RR, 3 线程
sudo ./realtime_demo other 3                   # SCHED_OTHER 对照组
```

### 性能实测与出图

```bash
python3 scripts/perf_measure.py               # 全部基准测试
python3 scripts/perf_measure.py --nice        # 仅 nice 值影响
python3 scripts/perf_measure.py --rt          # 仅实时策略对比
```

