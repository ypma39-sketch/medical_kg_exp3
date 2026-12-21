# 医疗知识图谱对话系统实现
## 一、环境部署
### tugraph启动
docker启动示例，浏览器访问```http://localhost:7070```，登录管理界面，新建图项目**medical_course_2026**
``` 
docker run -d -p 7070:7070 -p 7687:7687 -p 9090:9090 \
--name tugraph_demo \
-v D:\tugraph\tugraph_data:/var/lib/lgraph/data \
-v D:\tugraph\tugraph_log:/var/log/lgraph_log \
tugraph/tugraph-runtime-centos7:4.5.1 \
lgraph_server -d run --enable_plugin true
```
### .env配置正确

### 虚拟环境.venv激活


///////////////
## 二、图谱构建
### （一）原始对话清洗

### （二）规则 NER/LLM‑NER 实体抽取


### （三）规则 RE/LLM‑RE 关系抽取

### （四）实体规范化融合

### （五）导出 csv并导入tugraph

### （六）图谱质量评估

## 三、基础text2Cypher
### 配置大模型接口

### 实现prompt构造与生成模块

### 自然语言到cypher的基础转换

### 交互式问答系统


## 四、功能测试与对比
### Schema感知

### 简历text2Cypher测试集

### 基线对比和消融实验
