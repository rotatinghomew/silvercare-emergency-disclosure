# 夜班转诊的急诊认证与最小披露

本地转诊资料、值守核验事实、临床资格与原机构联络台。项目中的人员、组织、地点、编号和业务记录均为合成资料。

## 运行

使用 Python 3.11，仅依赖标准库。

```sh
python3 -m unittest discover -s tests -v
python3 peer_source.py --port 8765
```

在另一个终端查询本机服务。

```sh
curl --fail http://127.0.0.1:8765/records
```

## 本地来源接口

`GET /health` 查询资料服务是否就绪。`GET /records` 给出资料名。
`GET /records/{catalog}` 返回该类资料的 `records` 数组，`GET /records/{catalog}/{id}` 返回单条资料。
时间标记用带时差的 ISO 8601 字符串。同一份业务对象各次变化用新行表示，由各自资料的事件时间和收悉时间区分。空值表示来源未填写或未知，不代表否定。

## 资料口径

receiving_staff 标明人员源账号和稳定人员编号。staff_shifts 与 qualifications 分别由排班机构、资质登记方提供。transfers 是接诊交接单。transfer_changes 记录错人更正、关闭事件及到达时间。normal_grants 是常规授权台给出的有效范围。
record_versions 采用合成禁忌标志，不含真实临床数据或手机号。contact_relay 是代呼叫的站点引用。disclosure_rules 给每类转诊的字段上界及联络授权。requests 和 approvals 里字段组源于各自提交者。released_fields 是原机构实际交付过的范围证据。

## 合作方回执

`fixtures/operations.json` 给出合作方接收的消息类型与字段。
`POST /partner/{operation}` 还需带调用方的 `message_id`。服务保留收到的消息和对应回执。相同消息编号和内容可重复提交，消息内容不同返回 409。
`GET /partner/{operation}/{message_id}` 查询该合作方是否记录了消息以及它的回执。
部分消息模拟记录后连接异常，`lost_replies` 中的消息在首次提交时返回 503，查询仍能找到真实回执。
合作方回执证明这一方处理了消息，整个业务是否获准由各方各自的数据和承诺决定。此本地服务只在运行期间保留接口接收记录，使用同一合作方进程可连续观察记录。

