---
layout: home
title: 张恒华 | 科研与开发笔记
titleTemplate: false
head:
  - - link
    - rel: canonical
      href: https://zhh2001.github.io/
  - - meta
    - property: og:title
      content: 张恒华 | 科研与开发笔记
  - - meta
    - property: og:description
      content: 张恒华的个人网站，记录软件定义网络、P4、带内网络遥测和软件开发的学习笔记，收录个人简历与科研成果。
  - - meta
    - property: og:url
      content: https://zhh2001.github.io/
  - - meta
    - property: og:type
      content: website
  - - meta
    - name: twitter:title
      content: 张恒华 | 科研与开发笔记
  - - meta
    - name: twitter:description
      content: 张恒华的个人网站，记录软件定义网络、P4、带内网络遥测和软件开发的学习笔记，收录个人简历与科研成果。
hero:
  name: 张恒华
  text: 技术爱好者
  tagline: SDN, PDP, P4, INT, P4Net
  image:
    src: /typewriter.svg
    alt: Typewriter
  actions:
    - theme: brand
      text: Study Notes
      link: /sdn/
    - theme: alt
      text: About Me
      link: /resume
features:
  - title: P4Net
    details: 面向 BMv2 和 P4Runtime 实验的 Python 框架，集成拓扑管理、流水线下发和交互调试。
    link: https://zhh2001.github.io/p4net/zh/getting-started/quickstart/
    linkText: 快速上手
  - title: P4 教程
    details: 涵盖 P4 语法、V1Model 架构和 BMv2 实验，配有二层转发和 IPv4 路由示例。
    link: https://github.com/zhh2001/p4-language-guide-zh
    linkText: 阅读教程
  - title: P4Runtime 实验
    details: 基于 P4Net 和 Python 的控制平面实验，涵盖流水线配置、表项读写、Packet I/O 和主备仲裁。
    link: https://github.com/zhh2001/p4runtime-cn-labs
    linkText: 查看实验
---

---

<script setup>
import { VPTeamMembers } from 'vitepress/theme';

const members = [
  {
    avatar: '/avatar.jpg',
    name: 'Henghua Zhang',
    title: 'SDN Researcher',
    org: 'SUES',
    orgLink: 'https://www.sues.edu.cn/',
    desc: 'Focused on programmable networks, in-band network telemetry',
    links: [
      { icon: 'googlescholar', link: 'https://scholar.google.com/citations?user=nCPBFuMAAAAJ' },
      { icon: 'orcid', link: 'https://orcid.org/0009-0005-9456-8936' },
      { icon: 'github', link: 'https://github.com/zhh2001' },
      { icon: 'csdn', link: 'https://blog.csdn.net/qq_43133192' },
      { icon: 'leetcode', link: 'https://leetcode.cn/u/zhanghenghua/' },
      { icon: 'qq', link: 'mailto:1652709417@qq.com' },
    ],
  },
]
</script>

<VPTeamMembers :members />
