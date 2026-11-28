# 机房遥测帧的上下文编码与局部取证

事件序列描述归档动作。checkpoint 建立新世代的完整字典，same 沿用相同源的有效值，unknown 明示缺值。所有负荷和字节预算为合成。 数字 delta 加到前一帧已知值上，checkpoint 为其字典里的每个键提供共同起值。扩展 tag 7 的原始负载只有字节，没有其字典变更描述。

资料目录 inputs 包含 wire.frame、frames.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
