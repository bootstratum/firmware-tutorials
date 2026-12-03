# firmware-tutorials

系统、可跟练的 BIOS/UEFI 固件教程，面向初学者和想补齐底层基础的工程师。

本仓库是 [Bootstratum](https://github.com/bootstratum)（启动层）的教程主仓库，由 [Blue T-Rex](https://github.com/BlueT-Rex) 发起维护。

**内核之前 / Before the kernel.**

## 为什么要有这个仓库

BIOS/UEFI 很少在学校里被系统讲授，市面上可跟练的教程也很少。本系列从 CPU 复位之后做什么开始，不从环境搭建开始。

## 《开机时到底发生了什么》

用 SEC / PEI / DXE / BDS 讲清启动路径。第 1 课不需要实验环境。

- [第 1 课　按下复位之后，CPU 先去哪儿？](docs/what-happens-at-boot/01-where-does-the-cpu-go-after-reset.md)

后续课程仍在撰写。

相关的 AI Agent skills 与 playbooks 在 [firmware-skills](https://github.com/bootstratum/firmware-skills)。

## 许可

本仓库的文档默认采用 [CC BY 4.0](LICENSE)。若后续加入示例代码，代码部分将另行标明 [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)。

## 参与

见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 报告。
