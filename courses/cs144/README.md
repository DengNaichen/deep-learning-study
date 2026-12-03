# Stanford CS144 资料

## 采用版本

- 课程版本：Stanford CS144 **Fall 2026**（主讲：Keith Winstein）
- 记录日期：2026-12-03
- Starter 代码库：`imp`（C++23，替代早期的 `minnow` 和 `sponge`）
- 官方测试环境参考：Ubuntu 26.04 LTS、`g++ 15.2.0`
- 自学节奏按课程内容顺序推进，不跟随学校当期截止日期。

## 官方入口

- [课程主页（Fall 2026）](https://cs144.github.io/)
- [官方 Starter 代码仓库（imp）](https://github.com/cs144/imp)
- Syllabus / Logistics Handout：[本地 PDF](materials/logistics.pdf) · [在线版](https://cs144.github.io/logistics.pdf)
- [Lab FAQ](https://cs144.github.io/lab_faq.html)
- [VM 环境说明](https://stanford.edu/class/cs144/vm_howto/)
- 历史入口记录：[cs144.stanford.edu](https://cs144.stanford.edu/) · [Stanford 课程说明](https://bulletin.stanford.edu/courses/2075241)

## Lab Checkpoints（Fall 2026）

已于 2026-12-03 下载到本地 [materials/assignments/](materials/assignments/)（来源：`https://cs144.github.io/assignments/`）。

| Checkpoint | 主题 | 本地 PDF | 官方在线 |
|---|---|---|---|
| Checkpoint 0 | Networking warmup（环境、`webget`、`ByteStream`） | [check0.pdf](materials/assignments/check0.pdf) | [在线版](https://cs144.github.io/assignments/check0.pdf) |
| Checkpoint 1 | Stitching substrings into a byte stream（`Reassembler`） | [check1.pdf](materials/assignments/check1.pdf) | [在线版](https://cs144.github.io/assignments/check1.pdf) |
| Checkpoint 2 | The TCP receiver（`TCPReceiver`、序列号回绕） | [check2.pdf](materials/assignments/check2.pdf) | [在线版](https://cs144.github.io/assignments/check2.pdf) |
| Checkpoint 3 | The TCP sender（`TCPSender`、超时重传与窗口） | [check3.pdf](materials/assignments/check3.pdf) | [在线版](https://cs144.github.io/assignments/check3.pdf) |
| Checkpoint 4 | Measuring the real world（真实网络测量） | [check4.pdf](materials/assignments/check4.pdf) | [在线版](https://cs144.github.io/assignments/check4.pdf) |
| Checkpoint 5 | Down the stack（`NetworkInterface`、ARP） | [check5.pdf](materials/assignments/check5.pdf) | [在线版](https://cs144.github.io/assignments/check5.pdf) |
| Checkpoint 6 | Building an IP router（最长前缀匹配、TTL 与转发） | [check6.pdf](materials/assignments/check6.pdf) | [在线版](https://cs144.github.io/assignments/check6.pdf) |
| Checkpoint 7 | Making an Internet + something creative | [check7.pdf](materials/assignments/check7.pdf) | [在线版](https://cs144.github.io/assignments/check7.pdf) |

## 官方课程视频与讲义

### 完整课程视频

- **Stanford CS144 公开录播合集（Nick McKeown & Philip Levis）**：[YouTube 完整播放列表](https://www.youtube.com/playlist?list=PL6RdenZrxrw9inR-IJv-erlOKRHjymxMN)
  单集短小，按模块拆分，适合做对应 Checkpoint 时按主题观看。

### Fall 2026 官方讲义、Slides 与专题视频（Keith Winstein）

全部 Slides 和 Lecture Notes 已于 2026-12-03 下载/导出为 PDF，保存在 [materials/slides/](materials/slides/) 与 [materials/lecture-notes/](materials/lecture-notes/)。

| 周次 | 主题 | 本地 PDF | 在线资料与视频 |
|---|---|---|---|
| Week 1 | Course intro: stuff you should know about CS144 | [Slides](materials/slides/week01-course-intro.pdf) | [Slides](https://cs144.github.io/handouts/week-1-logistics.pdf) |
| Week 2 | Datagrams, encapsulation, and multiplexing | [Notes](materials/lecture-notes/week02-datagrams-encapsulation-multiplexing.pdf) | [Google Doc](https://docs.google.com/document/d/1uODk7ESsFE9Fz_aUaovu0gGX4rsb4WM-UXgoe5RoYfo/edit?usp=sharing) |
| Week 2 | Reliability from unreliability | [Slides](materials/slides/week02-reliability.pdf) · [Notes](materials/lecture-notes/week02-reliability.pdf) | [Slides](https://cs144.github.io/handouts/week-1-reliability.pdf) · [Google Doc](https://docs.google.com/document/d/1VInHwTMV_sY9u3EoKrC_JG4saDE5YM9n-RGETN4e9UE/edit?usp=sharing) |
| Week 3 | TCP I | [Slides](materials/slides/week03-tcp-1.pdf) · [Notes](materials/lecture-notes/week03-tcp-1.pdf) | [Slides](https://cs144.github.io/handouts/week-2-tcp.pdf) · [Google Doc](https://docs.google.com/document/d/1s6_yZ6zCZqw18q4mZbQXgXmTkufTDDgNYUhIgY5Kwu8/view) |
| Week 4 | TCP Particulars | [Slides](materials/slides/week04-tcp-particulars.pdf) | [Google Slides](https://docs.google.com/presentation/d/1GEFFm6FJ9G_0qlZEm8I8PPschbUfFB7drX9-wDf12Q8/edit?usp=sharing) |
| Week 4 | Packet Switching I | [Slides](materials/slides/week04-packet-switching-1.pdf) · [Notes](materials/lecture-notes/week04-packet-switching-1.pdf) | [Slides](https://cs144.github.io/handouts/week-3-packet-switching-a.pdf) · [Google Doc](https://docs.google.com/document/d/1bgj02U2J6MGObNMg0z7ajPSK2JlmRgSJO5OFwY-b_cc/edit?usp=sharing) |
| Week 5 | Why Congestion Control? | [Slides](materials/slides/week05-why-congestion-control.pdf) · [Notes](materials/lecture-notes/week05-why-congestion-control.pdf) | [Slides](https://cs144.github.io/handouts/week-4-why_congestion_control.pdf) · [Google Doc](https://docs.google.com/document/d/1e7A2xa_gAaFuZqJtQk6hE0gfMXYV_gO8l_AcXycMI1g/edit?usp=sharing) · [Video I](https://youtu.be/5YzdwZwRvqM) · [Video II](https://youtu.be/F0HZDfjIuJ0) |
| Week 5 | What Congestion Control? | [Slides](materials/slides/week05-what-congestion-control.pdf) · [Notes](materials/lecture-notes/week05-what-congestion-control.pdf) | [Slides](https://cs144.github.io/handouts/week-4-what_congestion_control.pdf) · [Google Doc](https://docs.google.com/document/d/1uCFpj9ttiqNYESQ1cNSWwcAdn_JiRj3C8-pmkrxoN6I/edit?usp=sharing) · [Video III](https://youtu.be/MKppF1xqgg8) |
| Week 5 | How Congestion Control | [Slides](materials/slides/week05-how-congestion-control.pdf) | [Slides](https://cs144.github.io/handouts/week-4-how_congestion_control.pdf) · [Video IV](https://youtu.be/380O6sRswRI) |
| Week 7 | Routing | [Slides](materials/slides/week07-routing.pdf) | [Slides](https://cs144.github.io/handouts/routing-intro.pdf) |
| Week 7 | The eras tour of home networking I & II | [Notes I](materials/lecture-notes/week07-home-networking-1.pdf) · [Notes II](materials/lecture-notes/week07-home-networking-2.pdf) | [Doc I](https://docs.google.com/document/d/1B31j3miOBaLSSLU-uvD5Z2wFjvHiCrScI5OI7HhWIv0/edit) · [Doc II](https://docs.google.com/document/d/1Yx1ZIVUGx2uRy_Vi6WICisM4nKurRNlk6Kn9bdMIG_8/edit) |
| Week 9 | Elastic Buffers | [Notes](materials/lecture-notes/week09-elastic-buffers.pdf) | [Google Doc](https://docs.google.com/document/d/1wI5lYYobn9quPmr_ViPF2D94OWtPA9eWO-TPmFZXxXM/edit?usp=sharing) |
| Week 10 | Internet security history & Internet security | [Slides](materials/slides/week10-internet-security-history.pdf) · [Notes](materials/lecture-notes/week10-internet-security.pdf) | [Slides](https://cs144.github.io/handouts/Winstein-Bad-Attitude-Guide-8April2016.pdf) · [Google Doc](https://docs.google.com/document/d/1R6aL2_ZNAR-oxFNpL6mtOlmfiMgtRDMqkXNJYeYEVAg/edit?usp=sharing) |

## 官方往年练习卷

- Midterm（2021 Fall）：[题目](https://cs144.github.io/exams/21fa-midterm.pdf) · [答案](https://cs144.github.io/exams/21fa-midterm-ans.pdf)
- Midterm（2023 Spring）：[题目](https://cs144.github.io/exams/sp23_midterm.pdf) · [答案](https://cs144.github.io/exams/sp23_midterm-ans.pdf)
- Final（2021 Fall）：[题目](https://cs144.github.io/exams/21fa-final.pdf) · [答案](https://cs144.github.io/exams/21fa-final-ans.pdf)
- Final（2023 Spring）：[题目](https://cs144.github.io/exams/sp23_final.pdf) · [答案](https://cs144.github.io/exams/sp23_final-ans.pdf)

## 配套教材与协议规范（按需查阅）

### 官方推荐可选教材

- [Peterson & Davie, Computer Networks: A Systems Approach](https://book.systemsapproach.org/)（免费开源在线版，系统视角贴合 CS144）
- [Kaashoek & Saltzer, Principles of Computer System Design（MIT OCW PDF）](https://ocw.mit.edu/courses/res-6-004-principles-of-computer-system-design-an-introduction-spring-2009/mitres6_033_s09_textbook.pdf)（重点看第 7–8 章：Networks & Fault Tolerance）
- Kurose & Ross, *Computer Networking: A Top-Down Approach*（《计算机网络：自顶向下方法》，适合补概念和图解）

### 核心 RFC 规范

- TCP：[RFC 9293](https://datatracker.ietf.org/doc/html/rfc9293)（现代综合版，取代经典 RFC 793）
- IPv4：[RFC 791](https://datatracker.ietf.org/doc/html/rfc791)
- ARP：[RFC 826](https://datatracker.ietf.org/doc/html/rfc826)

## C++ 与调试参考

- [C++ Reference（cppreference.com）](https://en.cppreference.com/)（官方推荐，避免看陈旧的 cplusplus.com）
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)（官方 handout 指定的现代 C++ / RAII 风格参考）
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)（理解底层 POSIX socket 系统调用）
- [Stanford CS107 GDB Guide](https://web.stanford.edu/class/archive/cs/cs107/cs107.1202/resources/gdb)（官方 Lab FAQ 推荐的 GDB 速查）
- [Wireshark](https://www.wireshark.org/)（配合 `tcpdump` / `tshark` 抓包分析真实报文）

### 常用环境与测试命令（`imp`）

Ubuntu/Debian 官方依赖包：

```sh
sudo apt update && sudo apt install git cmake gdb build-essential clang \
  clang-tidy clang-format gcc-doc pkg-config glibc-doc tcpdump tshark
```

编译与测试常用命令：

```sh
cmake -S . -B build
cmake --build build
cmake --build build --target check_webget
cmake --build build --target check0
cmake --build build --target format
cmake --build build --target tidy
```

## 目录

```text
materials/    课程 handout 和版本记录
notes/        网络概念、协议状态机和数据包分析
labs/         starter code、自己的 C++ 实现和测试记录
anki/drafts/  CS144 Anki 卡片草稿
```

不要复制公开仓库中的完成版或 writeup；注意网上大量博客基于旧版 `sponge` 或 `minnow`，接口与当前 `imp` 不同。
