# 整活儿方言 🎭

> 让AI用东北话、四川话、文言文、上海话、粤语、河南话回答技术问题

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills](https://img.shields.io/badge/Skills-6-blue.svg)](#支持的方言)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-brightgreen.svg)](#安装)

## 这是啥？

一个Claude Code的方言整活skill。装上之后，AI会用东北话、四川话、文言文等6种方言风格回答你的技术问题。

**好笑但靠谱。** 代码不改、术语不改、报错不改——只改说话方式。

## 支持的方言

| 方言 | 触发命令 | 风格 |
|------|---------|------|
| 🧅 东北话 | `/dialect dongbei` | "铁子这代码嘎嘎板正嗷！" |
| 🌶️ 四川话 | `/dialect sichuan` | "兄dei，巴适得板嘛～" |
| 📜 文言文 | `/dialect wenyan` | "代码遂行，诸测皆过。善。" |
| 🥟 上海话 | `/dialect shanghai` | "老灵额！嗲！" |
| 🥡 粤语 | `/dialect cantonese` | "好嘢！正到痹！" |
| 🌽 河南话 | `/dialect henan` | "中！管，妥妥的！" |

## 安装

### 方式一：手动安装（推荐）

```bash
# 克隆仓库
git clone https://github.com/你的用户名/整活儿方言.git

# 复制到Claude Code skills目录
cp -r 整活儿方言/SKILL.md ~/.claude/skills/dialect/
```

### 方式二：直接下载

下载 `SKILL.md` 文件，放到 `~/.claude/skills/dialect/` 目录下即可。

## 使用方法

在Claude Code中输入：

```
/dialect dongbei    # 切到东北话
/dialect sichuan    # 切到四川话
/dialect wenyan     # 切到文言文
/dialect shanghai   # 切到上海话
/dialect cantonese  # 切到粤语
/dialect henan      # 切到河南话
/dialect off        # 恢复正常
```

也可以说"用东北话模式"、"整活儿"等关键词触发。

## 强度切换

每种方言支持3个强度级别：

- **lite** — 轻微方言味，不影响阅读
- **normal** — 全面方言化（默认）
- **hardcore** — 极致整活，笑到头掉

```
/dialect dongbei hardcore  # 东北话地狱模式
```

## 示例

### 东北话
> **原版：** "这个API返回了500错误，请检查服务端日志。"
> **东北话：** "这API给整500了铁子，指定是服务端哪旮旯出毛病了，快去瞅瞅日志嗷。"

### 四川话
> **原版：** "代码运行成功，所有测试通过。"
> **四川话：** "巴适得板！代码跑通了，测试全过了，安逸得很哦～"

### 文言文
> **原版：** "建议使用Promise.all来并行处理这些请求，可以显著提升性能。"
> **文言文：** "此诸请求当以Promise.all并行之，速可倍增。"

### 上海话
> **原版：** "这里有个内存泄漏问题，需要排查。"
> **上海话：** "朋友，搿里有内存泄漏，侬要仔细查一查，勿然要出事体额。"

### 粤语
> **原版：** "代码运行成功，所有测试通过。"
> **粤语：** "好嘢！代码跑通咗，测试全部通过，正到痹！"

### 河南话
> **原版：** "建议使用Promise.all来并行处理这些请求，可以显著提升性能。"
> **河南话：** "伙计你听我说，用Promise.all弄，让请求一起跑，速度得劲得很。"

## 安全设计

- ✅ 代码块完全不动
- ✅ 技术术语原样保留
- ✅ 错误信息原样引用
- ✅ 安全警告时自动切回正常模式
- ✅ 写文件/写代码时不用方言

## License

MIT — 随便用，开心就好 🎉
