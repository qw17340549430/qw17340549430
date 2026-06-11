**es部署单机**



需要在东南亚预生产用k8s部署一个单机的es7.14

已经有了nfs: nfs-client

![image-20260522174847998](C:\Users\PC\Desktop\云计算\kubernetes.assets\image-20260522174847998.png)



流程

```yaml
---es 安装---
 
kubectl create -f https://download.elastic.co/downloads/eck/2.1.0/crds.yaml

kubectl apply -f https://download.elastic.co/downloads/eck/2.1.0/operator.yaml 
 
 
 #导入 uat-es-nfs.yaml
kubectl apply -f uat-es-nfs.yaml
```

```yaml
#uat-es-nfs.yaml

apiVersion: elasticsearch.k8s.elastic.co/v1
kind: Elasticsearch
metadata:
  name: uat
  namespace: uat
spec:
  version: 7.16.2
  image: docker.elastic.co/elasticsearch/elasticsearch:7.16.2
  http:
    tls:
      selfSignedCertificate:
        disabled: true
  secureSettings:
  - secretName: uat-es
  nodeSets:
  - name: nfs
    count: 1
    podTemplate:
      metadata:
        labels:
          disktype: nfs
      spec:
        volumes:
        - name: elasticsearch-data
          emptyDir: {}
        containers:
        - name: elasticsearch
          resources:
            requests:
              memory: 2G
          env:
          - name: ES_JAVA_OPTS
            value: "-Xms2g -Xmx2g"
        initContainers:
        - name: sysctl
          securityContext:
            privileged: true
          command: ['sh', '-c', 'sysctl -w vm.max_map_count=262144']
        - name: install-plugins
          command:
          - sh
          - -c
          - |
            bin/elasticsearch-plugin install --batch analysis-icu
            bin/elasticsearch-plugin install --batch elasticsearch-analysis-ik
            bin/elasticsearch-plugin install --batch analysis-kuromoji
            bin/elasticsearch-plugin install --batch analysis-phonetic
            bin/elasticsearch-plugin install --batch elasticsearch-analysis-pinyin
            bin/elasticsearch-plugin install --batch analysis-smartcn
            bin/elasticsearch-plugin install --batch ingest-attachment
        affinity:
          nodeAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
              nodeSelectorTerms:
              - matchExpressions:
                - key: platform
                  operator: In
                  values:
                  - uat
          podAntiAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                - key: elasticsearch.k8s.elastic.co/cluster-name
                  operator: In
                  values:
                  - uat
              topologyKey: "kubernetes.io/hostname"
    volumeClaimTemplates:
    - metadata:
        name: elasticsearch-data
      spec:
        accessModes:
        - ReadWriteOnce
        resources:
          requests:
            storage: 100Gi
        storageClassName: nfs-client
    config:
      node.roles: ["master", "data", "ingest"]
      xpack.ml.enabled: true
      xpack.watcher.enabled: true
      xpack.security.audit.enabled: true
      xpack.monitoring.enabled: true
      xpack.monitoring.elasticsearch.collection.enabled: true
      xpack.monitoring.collection.enabled: true
      xpack.security.authc.realms:
        native:
          native1:
            order: 1
      cluster:
        remote.connect: false
        publish:
          timeout: "120s"
          info_timeout: "20s"
        join.timeout: "90s"
        fault_detection:
          follower_check.retry_count: 5
          leader_check.retry_count: 5
        election.max_timeout: "30s"
        routing:
          allocation.node_concurrent_incoming_recoveries: 1
      node.attr.data: hot
      reindex.remote.whitelist: "192.168.38.19:9200"
```



解释：

```yaml
# 1. 核心标识：告诉K8s，这是用ECK管理的Elasticsearch资源
apiVersion: elasticsearch.k8s.elastic.co/v1  # ECK的固定API版本，不能改
kind: Elasticsearch                           # 资源类型：部署Elasticsearch，固定值
metadata:
  name: uat                             # ES集群名字叫 uat，自定义即可
  namespace: uat                        # ✅ 你必须加这行！部署到UAT命名空间（原文件漏了）
# 2. 集群全局配置
spec:
  version: 7.14.2          # ✅ 你要求的版本，原7.16.2必须改成这个
  image: docker.elastic.co/elasticsearch/elasticsearch:7.14.2  # ✅ 对应版本镜像
  http:
    tls:
      selfSignedCertificate:
        disabled: true     # 关闭HTTPS自签名证书（UAT测试环境用，方便访问）
  secureSettings:
  - secretName: uat-es     # 引用K8s密钥，存ES密码/密钥等敏感信息（不用必须删除，密码默认生成）
  
# 3. 节点集配置（核心：定义ES节点怎么部署）
nodeSets:
- name: nfs                # 节点组名称：nfs（标记用NFS存储）
  count: 1                 # 只启动1个ES节点（UAT测试环境，单节点够用）
# 4. Pod模板：定义ES容器的基础属性
podTemplate:
  metadata:
    labels:
      disktype: nfs        # 给Pod打标签：使用NFS磁盘（标记用）
  spec:
    volumes:
    - name: elasticsearch-data
      emptyDir: {}         # 临时存储（会被下面的NFS持久化覆盖，无用，保留即可）
      
# 5. ES容器资源配置
containers:
- name: elasticsearch
  resources:
    requests:
      memory: 2G           # 给ES分配最低2G内存
  env:
  - name: ES_JAVA_OPTS
    value: "-Xms2g -Xmx2g" # JVM堆内存：固定2G（ES最佳实践，不能改太大）
    
# 6. 初始化容器：ES启动前必须执行的脚本
initContainers:
# 6.1 设置内核参数（ES强制要求，不设置启动失败）
- name: sysctl
  securityContext:
    privileged: true       # 开启特权模式
  command: ['sh', '-c', 'sysctl -w vm.max_map_count=262144']

# 6.2 自动安装分词插件（中文/拼音/ICU等，业务必备）
- name: install-plugins
  command:
  - sh
  - c
  - |
    bin/elasticsearch-plugin install --batch analysis-icu
    bin/elasticsearch-plugin install --batch elasticsearch-analysis-ik  # 中文分词
    bin/elasticsearch-plugin install --batch analysis-kuromoji         # 日文分词
    bin/elasticsearch-plugin install --batch analysis-phonetic          # 音标分词
    bin/elasticsearch-plugin install --batch elasticsearch-analysis-pinyin # 拼音分词
    bin/elasticsearch-plugin install --batch analysis-smartcn          # 中文智能分词
    bin/elasticsearch-plugin install --batch ingest-attachment    # 附件解析（Word/PDF）
    
# 7. 调度规则：指定ES跑在哪些服务器上
affinity:
  # 7.1 节点亲和：强制ES只跑在标记了 platform=uat 的K8s节点上(不用必须删除，否则起不来)
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: platform
          operator: In
          values:
          - uat
  # 7.2 Pod反亲和：避免ES副本跑在同一台机器（单节点无用，扩容后高可用，可删可不删）
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchExpressions:
        - key: elasticsearch.k8s.elastic.co/cluster-name
          operator: In
          values:
          - uat
      topologyKey: "kubernetes.io/hostname"
      
# 8. ✅ 核心：NFS持久化存储（你的截图nfs-client直接用）
volumeClaimTemplates:
- metadata:
    name: elasticsearch-data
  spec:
    accessModes:
    - ReadWriteOnce       # 存储读写模式
    resources:
      requests:
        storage: 100Gi    # 分配100G存储空间
    storageClassName: nfs-client  # ✅ 你的NFS存储类名称，完全匹配
    
# 9. ES核心参数配置
config:
  # 9.1 单节点角色：主节点+数据节点+数据摄入节点（单节点必须全开）
  node.roles: ["master", "data", "ingest"]
  
  # 9.2 开启ES官方功能（X-Pack）
  xpack.ml.enabled: true                    # 开启机器学习
  xpack.watcher.enabled: true               # 开启告警
  xpack.security.audit.enabled: true        # 开启安全审计
  xpack.monitoring.enabled: true            # 开启集群监控
  xpack.monitoring.elasticsearch.collection.enabled: true
  xpack.monitoring.collection.enabled: true
  xpack.security.authc.realms:              # 账号密码认证（默认本地用户）
    native:
      native1:
        order: 1
  # 9.3 集群稳定性调优（UAT环境优化，不用改）
  cluster:
    remote.connect: false                   # 关闭远程集群连接
    publish.timeout: "120s"                 # 通信超时时间
    join.timeout: "90s"                     # 节点加入超时
    fault_detection:                       # 故障检测重试次数
      follower_check.retry_count: 5
      leader_check.retry_count: 5
    election.max_timeout: "30s"             # 主节点选举超时
    routing.allocation.node_concurrent_incoming_recoveries: 1  # 数据恢复并发数
  # 9.4 业务标记+远程配置
  node.attr.data: hot                       # 标记节点为热节点（单节点无用，保留）
  reindex.remote.whitelist: "192.168.38.19:9200"  # 远程数据迁移白名单，不删也没事


#获取 ES 默认密码命令
kubectl get secret uat-elastic-user -n uat -o go-template='{{.data.elastic|base64decode}}{{"\n"}}'
用户名 ：elastic

#查看安装的插件
kubectl exec -it elasticsearch-es-nfs-0 -- bin/elasticsearch-plugin list | grep analysis
```

若出现 elasticsearch-analysis-ik  # 中文分词 和 elasticsearch-analysis-pinyin # 拼音分词 插件安装不了，

在 initContainers: 下添加

```yaml
  - name: install-plugins
  command:
  - sh
  - c
  - |
    bin/elasticsearch-plugin install --batch analysis-icu 
   
    bin/elasticsearch-plugin install --batch https://release.infinilabs.com/analysis-ik/stable/elasticsearch-analysis-ik-7.14.2.zip                  # 中文分词插件
    bin/elasticsearch-plugin install --batch https://release.infinilabs.com/analysis-pinyin/stable/elasticsearch-analysis-pinyin-7.14.2.zip          # 拼音分词
    bin/elasticsearch-plugin install --batch https://release.infinilabs.com/analysis-stconvert/stable/elasticsearch-analysis-stconvert-7.14.2.zip  #中文简繁体、全半角转换插件
 
 
 #重启pod
kubectl delete pod elasticsearch-es-nfs-0
 #查看安装的插件
kubectl exec -it elasticsearch-es-nfs-0 -- bin/elasticsearch-plugin list | grep analysis   
```

