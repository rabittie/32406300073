# 知识图谱 Cypher 脚本

## 1. 说明

本文件用于定义知识图谱物联网设备管理平台的 Neo4j 属性图模型与 Cypher 操作脚本。

图模型包含以下节点标签：

- User：用户
- Gateway：网关
- Sensor：传感器
- Actuator：执行器
- Location：位置

图模型包含以下关系类型：

- BELONGS_TO：属于
- CONTROLS：控制
- CONNECTED_TO：连接
- LOCATED_IN：位于

原型中的 D3.js 图谱数据与以下 Cypher 示例保持一致。原型仅做界面模拟演示，不连接真实 Neo4j 数据库与硬件设备。

## 2. 清空数据库并创建约束

```cypher
MATCH (n)
DETACH DELETE n;

CREATE CONSTRAINT user_id_unique IF NOT EXISTS
FOR (u:User) REQUIRE u.userId IS UNIQUE;

CREATE CONSTRAINT gateway_id_unique IF NOT EXISTS
FOR (g:Gateway) REQUIRE g.gatewayId IS UNIQUE;

CREATE CONSTRAINT sensor_id_unique IF NOT EXISTS
FOR (s:Sensor) REQUIRE s.sensorId IS UNIQUE;

CREATE CONSTRAINT actuator_id_unique IF NOT EXISTS
FOR (a:Actuator) REQUIRE a.actuatorId IS UNIQUE;

CREATE CONSTRAINT location_id_unique IF NOT EXISTS
FOR (l:Location) REQUIRE l.locationId IS UNIQUE;
```

## 3. 创建节点与属性

```cypher
CREATE (u:User {
  userId: 'U001',
  userName: '张三',
  role: '普通用户'
});

CREATE (g:Gateway {
  gatewayId: 'G001',
  name: '网关 GW-01',
  protocol: 'MQTT'
});

CREATE (s1:Sensor {
  sensorId: 'S001',
  name: '温度传感器',
  type: '温度',
  value: 26.5,
  unit: '℃'
});

CREATE (s2:Sensor {
  sensorId: 'S002',
  name: '湿度传感器',
  type: '湿度',
  value: 45,
  unit: '%'
});

CREATE (a1:Actuator {
  actuatorId: 'A001',
  name: '继电器执行器',
  type: '开关',
  status: '空闲'
});

CREATE (a2:Actuator {
  actuatorId: 'A002',
  name: '空调执行器',
  type: '温度调节',
  status: '空闲'
});

CREATE (l1:Location {
  locationId: 'L001',
  name: '办公楼 3F',
  address: '广州市 办公楼 3 层'
});

CREATE (l2:Location {
  locationId: 'L002',
  name: '仓库 A 区',
  address: '广州市 仓库 A 区'
});
```

## 4. 创建设备与对象关系

```cypher
MATCH (u:User {userId: 'U001'}),
      (g:Gateway {gatewayId: 'G001'}),
      (s1:Sensor {sensorId: 'S001'}),
      (s2:Sensor {sensorId: 'S002'}),
      (a1:Actuator {actuatorId: 'A001'}),
      (a2:Actuator {actuatorId: 'A002'}),
      (l1:Location {locationId: 'L001'}),
      (l2:Location {locationId: 'L002'})

CREATE (u)-[:BELONGS_TO {since: '2026-01-01'}]->(g)
CREATE (u)-[:CONTROLS {action: '执行开关动作'}]->(a1)
CREATE (u)-[:CONTROLS {action: '调节温度'}]->(a2)
CREATE (g)-[:CONNECTED_TO {protocol: 'MQTT'}]->(s1)
CREATE (g)-[:CONNECTED_TO {protocol: 'MQTT'}]->(s2)
CREATE (g)-[:CONNECTED_TO {protocol: 'MQTT'}]->(a1)
CREATE (g)-[:CONNECTED_TO {protocol: 'MQTT'}]->(a2)
CREATE (g)-[:LOCATED_IN]->(l1)
CREATE (s1)-[:LOCATED_IN]->(l1)
CREATE (s2)-[:LOCATED_IN]->(l2)
CREATE (a1)-[:LOCATED_IN]->(l2)
CREATE (a2)-[:LOCATED_IN]->(l1);
```

## 5. 查询完整知识图谱

```cypher
MATCH (n)-[r]->(m)
RETURN n, r, m;
```

该查询用于图谱可视化初始化，返回所有节点和关系。

## 6. 查询单个节点及其直接关系

```cypher
MATCH (n)
WHERE n.sensorId = 'S001'
   OR n.actuatorId = 'A001'
   OR n.gatewayId = 'G001'
   OR n.userId = 'U001'
   OR n.locationId = 'L001'
OPTIONAL MATCH (n)-[r]-(m)
RETURN n, r, m;
```

该查询对应“查看设备详情”用例：点击节点后返回该实体的属性及其直接关系。

## 7. 查询某用户可控制的执行器

```cypher
MATCH (u:User {userId: 'U001'})-[:CONTROLS]->(a:Actuator)
RETURN u.userName AS userName,
       a.actuatorId AS actuatorId,
       a.name AS actuatorName,
       a.type AS actuatorType,
       a.status AS actuatorStatus;
```

该查询对应“通过图谱操控设备”用例中的权限与可控制设备查询。

## 8. 查询某个位置内的全部设备

```cypher
MATCH (l:Location {locationId: 'L001'})<-[:LOCATED_IN]-(d)
WHERE d:Sensor OR d:Actuator OR d:Gateway
RETURN l.name AS locationName,
       labels(d) AS deviceType,
       d.name AS deviceName;
```

该查询用于按位置查看设备拓扑。

## 9. 查询网关连接的设备

```cypher
MATCH (g:Gateway {gatewayId: 'G001'})-[:CONNECTED_TO]->(d)
RETURN g.name AS gatewayName,
       labels(d) AS deviceType,
       d.name AS deviceName;
```

该查询用于查看网关下挂载的传感器和执行器。

## 10. 模拟读取传感器属性

```cypher
MATCH (s:Sensor {sensorId: 'S001'})
SET s.value = 27.0,
    s.lastReadTime = datetime()
RETURN s.sensorId AS sensorId,
       s.name AS sensorName,
       s.type AS sensorType,
       s.value AS value,
       s.unit AS unit;
```

该脚本对应传感器动作“读取温度值”。原型中仅更新界面显示，不连接真实传感器。

## 11. 模拟下发执行器控制指令

```cypher
MATCH (u:User {userId: 'U001'})-[:CONTROLS]->(a:Actuator {actuatorId: 'A001'})
SET a.status = '执行中',
    a.lastCommand = '执行开关动作',
    a.lastCommandTime = datetime()
RETURN u.userName AS operator,
       a.actuatorId AS actuatorId,
       a.name AS actuatorName,
       a.status AS status,
       a.lastCommand AS lastCommand;
```

执行成功后，可继续更新执行器状态：

```cypher
MATCH (a:Actuator {actuatorId: 'A001'})
SET a.status = '空闲'
RETURN a;
```

## 12. 查询用户、网关、执行器与位置的关系链

```cypher
MATCH path = (u:User {userId: 'U001'})-[:BELONGS_TO]->(g:Gateway)
             -[:CONNECTED_TO]->(a:Actuator)
             -[:LOCATED_IN]->(l:Location)
RETURN path;
```

该查询用于验证跨实体关系链是否与用例顺序图一致。

## 13. 删除某个设备节点及其关系

```cypher
MATCH (a:Actuator {actuatorId: 'A002'})
DETACH DELETE a;
```

该脚本对应系统管理员“管理设备节点与关系”用例中的删除节点操作。

## 14. 与模型文件的对应关系

| 模型内容 | 文件 |
| :--- | :--- |
| 实体、关系、属性与动作说明 | `需求与设计说明.md` |
| 用例与用例描述 | `用例图.puml`、`核心用例描述.md` |
| 核心类图 | `类图.puml` |
| 设备控制顺序图 | `顺序图.puml` |
| 执行器状态图 | `状态图.puml` |
| 系统组件图 | `组件图.puml` |
| 系统部署图 | `部署图.puml` |
| 界面原型 | `原型/index.html`、`界面原型.puml` |