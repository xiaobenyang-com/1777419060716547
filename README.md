# 字符索引字符串处理工具 char-index

一个基于字符索引的字符串操作协议服务器，适用于需要精确字符定位的测试代码生成和数据处理场景。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| find_nth_char | Find index of nth occurrence of a character. Returns -1 if not found. |
| find_all_char_indices | Find all indices where a character appears. Returns empty list if not found. |
| find_nth_substring | Find starting index of nth occurrence of a substring. Returns -1 if not found. |
| find_all_substring_indices | Find all starting indices where a substring appears (includes overlaps). |
| split_at_indices | Split text at exact index positions. Indices auto-sorted and deduplicated. |
| insert_at_index | Insert text at index position without replacing. Supports negative indices. |
| delete_range | Delete characters in range [start, end). |
| replace_range | Replace characters in range [start, end) with new text. |
| find_regex_matches | Find all regex matches with positions. Returns list of {start, end, match} dicts. |
| extract_between_markers | Extract content between markers with positions. Returns dict with content and position info. |
| count_chars | Count character statistics. Returns dict with total, without_spaces, letters, digits, spaces, special. |
| extract_substrings | Extract substrings by index ranges. Supports negative indices and omitting end. Returns list of {start, end, substring, length} dicts. |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419060716547](https://mcp.xiaobenyang.com/inspector/1777419060716547)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419060716547](https://mcp.xiaobenyang.com/inspector/1777419060716547)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "字符索引字符串处理工具": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419060716547/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "字符索引字符串处理工具": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419060716547/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "字符索引字符串处理工具": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419060716547",
          },
          "transport": "stdio"
        }
      }
}

```
