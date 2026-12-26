---
layout: page
sidebar: false
aside: false
title: 友情链接
description: 张恒华的友情链接，收录个人博客和朋友、同学、老师的网站，并提供友链申请条件与留言方式。
head:
  - - link
    - rel: canonical
      href: https://zhh2001.github.io/links
  - - meta
    - property: og:title
      content: 友情链接 | 张恒华
  - - meta
    - property: og:description
      content: 张恒华的友情链接，收录个人博客和朋友、同学、老师的网站，并提供友链申请条件与留言方式。
  - - meta
    - property: og:url
      content: https://zhh2001.github.io/links
  - - meta
    - property: og:type
      content: website
  - - meta
    - name: twitter:title
      content: 友情链接 | 张恒华
  - - meta
    - name: twitter:description
      content: 张恒华的友情链接，收录个人博客和朋友、同学、老师的网站，并提供友链申请条件与留言方式。
---

<script setup>
import {
  VPTeamPage,
  VPTeamPageTitle,
  VPTeamMembers,
  VPTeamPageSection
} from 'vitepress/theme'
import { members, friends } from './.vitepress/theme/links-data.js'

// VPTeamMembers 按传入顺序渲染卡片，两个分组分别设置样式
function vFeatured(el, { value }) {
  el.querySelectorAll('.VPTeamMembersItem').forEach((card, index) => {
    card.classList.toggle('featured', value[index]?.featured === true)
  })
}
</script>

<VPTeamPage>
  <VPTeamPageTitle>
    <template #title>友情链接</template>
    <template #lead>
      各路大佬 | <a class="apply-link" href="#apply" target="_self">申请友链</a>
    </template>
  </VPTeamPageTitle>
  <VPTeamMembers v-featured="members" size="small" :members="members" />
  <VPTeamPageSection>
    <template #title>成长路上</template>
    <template #lead>朋友、同学、老师</template>
    <template #members>
      <VPTeamMembers v-featured="friends" size="small" :members="friends" />
    </template>
  </VPTeamPageSection>
</VPTeamPage>

<div style="text-align: center">
  <h2 id="apply" tabindex="-1">申请友链</h2>
  <div style="margin: 16px 0 8px;">
    <strong>申请条件</strong>
    <p>1. 请确定贵站可以稳定运营；</p>
    <p>2. 博客更新有一定的活跃度；</p>
    <p>3. 申请前添加本站至您的友链</p>
  </div>
  <div style="margin-bottom: 8px;">
    <strong>申请须知</strong>
    <p>本站会定期清理长时间无法访问的网站</p>
  </div>
  <div style="margin-bottom: 6px;">
    <strong>申请方式</strong>
    <p>请在本页评论区留言以下信息：</p>
    <p>1. 网站名称和地址（必须）</p>
    <p>2. 网站描述和Logo（可选）</p>
    <p>3. 各社交平台链接（可选）</p>
  </div>
</div>

<Comments />

<style scoped>
.apply-link {
  color: var(--vp-c-brand-1);
  text-decoration: underline;
  text-underline-offset: 2px;
}

#apply {
  scroll-margin-top: calc(var(--vp-nav-height) + 16px);
  font-size: 24px;
  font-weight: bold;
}

:deep(.VPTeamMembersItem.featured .profile) {
  border-radius: inherit;
  background-image:
    radial-gradient(ellipse at top left, #ffba7b40, transparent 65%),
    radial-gradient(ellipse at bottom right, #ac92ff40, transparent 65%),
    linear-gradient(135deg, transparent 20%, #ff8fac26 65%, transparent);
  box-shadow: inset 0 0 0 1px #ec91ae38;
}
</style>
