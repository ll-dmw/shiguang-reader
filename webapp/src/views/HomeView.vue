<script setup lang="ts">
import { computed, ref } from 'vue'

type Filter = 'all' | 'unread' | 'read'

interface Bookmark {
  id: number
  title: string
  url: string
  source: string
  date: string
  excerpt: string
  tags: string[]
  read: boolean
  icon: 'document' | 'leaf' | 'link' | 'book'
}

const filter = ref<Filter>('all')
const query = ref('')
const showAddDialog = ref(false)
const showToast = ref(false)
const newBookmark = ref({ title: '', url: '', note: '' })
const formError = ref('')
const quoteIndex = ref(0)

const quotes = [
  {
    text: '阅读是一种慢的能力。它让我们在快速变化的世界里，依然有机会停下来，和更大的思想相遇。',
    author: '梁文道',
  },
  {
    text: '所谓阅读，就是在别人借给你的光里，看见自己的路。',
    author: '赫尔曼·黑塞',
  },
  {
    text: '书不是用来装满头脑的，而是用来点亮头脑的。',
    author: '佚名',
  },
]

const activeQuote = computed(() => quotes[quoteIndex.value])

const additionalTitles = [
  '如何建立一套不会半途而废的阅读系统',
  '设计中的留白：让重要的内容自然出现',
  '我们为什么需要长期主义',
  '从信息收藏到知识创造',
  '写给普通人的人工智能入门',
  '一份简单但有效的周复盘指南',
  '创造力来自怎样的日常练习',
  '重新认识专注：注意力是一种选择',
  '产品经理的用户访谈手册',
  '把复杂问题讲清楚的五个方法',
  '构建第二大脑之前，先学会忘记',
  '优秀界面背后的排版秩序',
  '阅读经典作品的三种路径',
  '独立开发者如何找到真实需求',
  '少即是多：数字生活整理术',
  '理解世界，也理解自己的位置',
  '写作前最值得回答的一个问题',
  '知识工作者的深度工作清单',
  '从一本书开始改变生活节奏',
  '好问题比标准答案更有价值',
]

const additionalBookmarks: Bookmark[] = additionalTitles.map((title, index) => ({
  id: index + 10,
  title,
  url: `https://example.com/reading-${index + 1}`,
  source: index % 3 === 0 ? '少数派' : index % 3 === 1 ? '豆瓣阅读' : '个人博客',
  date: `2026-08-${String(28 - index).padStart(2, '0')}`,
  excerpt: '一篇值得慢下来阅读的文章，记录方法、经验，以及那些能够长期留下来的思考。',
  tags: index % 2 === 0 ? ['阅读', '思考'] : ['方法', '成长'],
  read: index < 14,
  icon: index % 3 === 0 ? 'leaf' : index % 3 === 1 ? 'book' : 'document',
}))

const bookmarks = ref<Bookmark[]>([
  {
    id: 1,
    title: '当我们谈论深度学习时，我们在谈论什么？',
    url: 'https://example.com/deep-learning',
    source: '知乎专栏',
    date: '2026-09-08',
    excerpt: '深度学习并不神秘，它是一种逼近复杂性的工程方法。真正重要的，是理解问题、选择边界。',
    tags: ['人工智能', '技术文章'],
    read: false,
    icon: 'document',
  },
  {
    id: 2,
    title: '阅读的意义：在不确定的世界里，建立自己的坐标',
    url: 'https://example.com/reading',
    source: '得到',
    date: '2026-09-06',
    excerpt: '阅读不是逃避现实，而是在更大的时空中理解自己。好的书会让你看见更多可能性。',
    tags: ['阅读', '个人成长'],
    read: true,
    icon: 'leaf',
  },
  {
    id: 3,
    title: '从 0 到 1：个人知识库的构建方法',
    url: 'https://example.com/knowledge-base',
    source: 'Notion 中文社区',
    date: '2026-09-03',
    excerpt: '如何用简单的工具，建立可持续的知识管理系统？这篇文章分享了一套清晰的实践框架。',
    tags: ['效率', '知识管理'],
    read: false,
    icon: 'book',
  },
  {
    id: 4,
    title: '写作是思考的延伸',
    url: 'https://example.com/writing',
    source: 'Nature',
    date: '2026-08-29',
    excerpt: '优秀的写作者，往往也是更善于思考的人。本文从认知科学的角度，探讨写作与思考。',
    tags: ['写作', '认知科学'],
    read: true,
    icon: 'link',
  },
  ...additionalBookmarks,
])

const counts = computed(() => ({
  all: bookmarks.value.length,
  unread: bookmarks.value.filter((item) => !item.read).length,
  read: bookmarks.value.filter((item) => item.read).length,
}))

const visibleBookmarks = computed(() => {
  const keyword = query.value.trim().toLowerCase()
  return bookmarks.value.filter((item) => {
    const matchesFilter =
      filter.value === 'all' || (filter.value === 'read' ? item.read : !item.read)
    const searchable = [item.title, item.url, item.excerpt, item.tags.join(' ')]
      .join(' ')
      .toLowerCase()
    return matchesFilter && (!keyword || searchable.includes(keyword))
  })
})

const toggleRead = (bookmark: Bookmark) => {
  bookmark.read = !bookmark.read
}

const getSafeHttpUrl = (value: string): URL | null => {
  try {
    const parsedUrl = new URL(value)
    return parsedUrl.protocol === 'https:' || parsedUrl.protocol === 'http:' ? parsedUrl : null
  } catch {
    return null
  }
}

const isSafeHttpUrl = (value: string) => getSafeHttpUrl(value) !== null

const showAllBookmarks = () => {
  filter.value = 'all'
  query.value = ''
  window.requestAnimationFrame(() => document.querySelector('#recent')?.scrollIntoView())
}

const continueReading = () => {
  filter.value = 'unread'
  window.requestAnimationFrame(() => document.querySelector('#recent')?.scrollIntoView())
}

const writeQuoteThought = () => {
  newBookmark.value = {
    title: `关于「${activeQuote.value.author}摘录」的想法`,
    url: `https://shiguang.local/quote/${quoteIndex.value + 1}`,
    note: '',
  }
  showAddDialog.value = true
}

const submitBookmark = () => {
  const title = newBookmark.value.title.trim()
  const url = newBookmark.value.url.trim()
  if (!title || !url) {
    formError.value = '请填写标题和网址。'
    return
  }

  const parsedUrl = getSafeHttpUrl(url)
  if (!parsedUrl) {
    formError.value = '仅支持以 http:// 或 https:// 开头的网址。'
    return
  }

  bookmarks.value.unshift({
    id: Date.now(),
    title,
    url: parsedUrl.href,
    source: parsedUrl.hostname.replace(/^www\./, ''),
    date: new Intl.DateTimeFormat('zh-CN').format(new Date()),
    excerpt: newBookmark.value.note.trim() || '刚刚收藏，等待你读完后留下自己的想法。',
    tags: ['新收藏'],
    read: false,
    icon: 'document',
  })
  newBookmark.value = { title: '', url: '', note: '' }
  formError.value = ''
  showAddDialog.value = false
  showToast.value = true
  window.setTimeout(() => (showToast.value = false), 2200)
}
</script>

<template>
  <div class="shiguang-shell">
    <aside class="reading-sidebar">
      <div class="brand-block">
        <span class="brand-mark" aria-hidden="true"
          ><svg viewBox="0 0 24 24"><path d="M6 3.5h11.5v17l-5.75-3.5L6 20.5z" /></svg
        ></span>
        <div><strong>拾光</strong><span>阅读 · 思考 · 成为更好的自己</span></div>
      </div>
      <nav class="side-navigation" aria-label="主导航">
        <a class="is-active" href="#"><span>⌂</span>今日阅读</a>
        <a href="#recent"><span>▱</span>我的收藏</a>
        <a href="#recent" @click="filter = 'unread'"><span>◷</span>待读清单</a>
        <a href="#quote"><span>▤</span>摘录笔记</a>
        <a href="#recent"><span>#</span>标签</a>
        <a href="#"><span>□</span>归档</a>
      </nav>
      <div class="collection-block">
        <div class="collection-heading">
          <span>我的合集</span
          ><button aria-label="收藏内容并稍后整理到合集" @click="showAddDialog = true">＋</button>
        </div>
        <a href="#recent">⌑　产品设计</a><a href="#recent">⌑　写作灵感</a
        ><a href="#recent">⌑　技术文章</a>
      </div>
      <p class="sidebar-note">在阅读中，遇见更大的自己。</p>
    </aside>

    <main class="reading-main">
      <header class="top-tools">
        <label class="search-field"
          ><span aria-hidden="true">⌕</span
          ><input v-model="query" type="search" placeholder="搜索标题、网址或笔记"
        /></label>
        <button class="add-button" type="button" @click="showAddDialog = true">
          ＋　收藏新内容
        </button>
      </header>
      <section class="intro-section">
        <h1>把读过的，变成留下来的</h1>
        <p>收藏不是终点，读完、摘录，再写下一点自己的想法。</p>
      </section>
      <div class="filter-row" aria-label="收藏筛选">
        <button :class="{ 'is-active': filter === 'all' }" @click="filter = 'all'">
          全部　{{ counts.all }}
        </button>
        <button :class="{ 'is-active': filter === 'unread' }" @click="filter = 'unread'">
          待读　{{ counts.unread }}
        </button>
        <button :class="{ 'is-active': filter === 'read' }" @click="filter = 'read'">
          已读　{{ counts.read }}
        </button>
      </div>

      <section class="timeline-section continue-section">
        <div class="section-heading">
          <span class="thread-marker is-solid"></span>
          <h2>继续阅读</h2>
          <button class="section-more" type="button" @click="showAllBookmarks">查看全部　›</button>
        </div>
        <article class="continue-row">
          <div class="bookmark-thumb">▤</div>
          <div class="continue-copy">
            <h3>好的产品，首先要解决真实的问题</h3>
            <p class="item-meta">少数派　·　2026-09-09</p>
            <p class="item-excerpt">
              从用户需求、产品设计到长期价值，聊聊产品思维中最重要的那条线。
            </p>
          </div>
          <div class="reading-progress">
            <button type="button" @click="continueReading">继续阅读　›</button>
            <div><span style="width: 68%"></span></div>
            <small>已读 68%</small>
          </div>
        </article>
      </section>

      <section id="recent" class="timeline-section recent-section">
        <div class="section-heading">
          <span class="thread-marker is-solid"></span>
          <h2>最近收藏</h2>
          <span class="result-count">{{ visibleBookmarks.length }} 篇</span>
          <button class="section-more" type="button" @click="showAllBookmarks">查看全部　›</button>
        </div>
        <div v-if="visibleBookmarks.length" class="bookmark-list">
          <article v-for="bookmark in visibleBookmarks" :key="bookmark.id" class="bookmark-row">
            <span class="thread-marker" :class="{ 'is-solid': bookmark.read }"></span>
            <div class="bookmark-thumb" :class="`thumb-${bookmark.icon}`">
              <span v-if="bookmark.icon === 'leaf'">⌁</span
              ><span v-else-if="bookmark.icon === 'link'">↗</span><span v-else>▤</span>
            </div>
            <div class="bookmark-copy">
              <a
                v-if="isSafeHttpUrl(bookmark.url)"
                :href="bookmark.url"
                target="_blank"
                rel="noreferrer"
                >{{ bookmark.title }}</a
              ><span v-else class="bookmark-title">{{ bookmark.title }}</span>
              <p class="item-meta">{{ bookmark.source }}　·　{{ bookmark.date }}</p>
              <p class="item-excerpt">{{ bookmark.excerpt }}</p>
            </div>
            <div class="bookmark-state">
              <div class="tag-line">
                <span v-for="tag in bookmark.tags" :key="tag"># {{ tag }}</span>
              </div>
              <button type="button" @click="toggleRead(bookmark)">
                <span class="state-dot" :class="{ 'is-read': bookmark.read }">{{
                  bookmark.read ? '✓' : ''
                }}</span
                >{{ bookmark.read ? '已读' : '待读' }}
              </button>
            </div>
          </article>
        </div>
        <div v-else class="empty-state">没有找到相关收藏，换个关键词试试。</div>
      </section>
    </main>

    <aside id="quote" class="insight-rail">
      <div class="rail-motto">专注阅读<br />积累思考<br />让时间更有重量</div>
      <div class="quote-panel">
        <div class="quote-heading">
          <h2>今日摘录</h2>
          <button type="button" @click="quoteIndex = (quoteIndex + 1) % quotes.length">
            换一条　↻
          </button>
        </div>
        <blockquote>“{{ activeQuote.text }}”</blockquote>
        <cite>—— {{ activeQuote.author }}</cite
        ><button class="thought-button" type="button" @click="writeQuoteThought">
          ✎　写下想法
        </button>
      </div>
      <div class="rail-signature">
        <span>⌁</span>
        <p>读过的每一页<br />都会在未来的某一天<br />重新遇见你</p>
      </div>
    </aside>

    <div class="mobile-header">
      <div><strong>拾光</strong><span>阅读，让更好的自己慢慢出现</span></div>
      <button @click="showAddDialog = true">▱　收藏</button>
    </div>
    <nav class="mobile-navigation" aria-label="移动端导航">
      <a class="is-active" href="#">▤<span>阅读</span></a
      ><a href="#recent">▱<span>收藏</span></a
      ><a href="#quote">▧<span>摘录</span></a
      ><a href="#recent">◇<span>标签</span></a>
    </nav>

    <transition name="fade"
      ><div v-if="showAddDialog" class="dialog-backdrop" @click.self="showAddDialog = false">
        <form class="add-dialog" @submit.prevent="submitBookmark">
          <button
            class="dialog-close"
            type="button"
            aria-label="关闭"
            @click="showAddDialog = false"
          >
            ×
          </button>
          <h2>收藏新内容</h2>
          <p>先把它收好，读完后再留下自己的思考。</p>
          <p v-if="formError" class="form-error" role="alert">{{ formError }}</p>
          <label
            >标题<input
              v-model="newBookmark.title"
              required
              placeholder="这篇内容讲了什么？" /></label
          ><label
            >网址<input
              v-model="newBookmark.url"
              required
              type="url"
              inputmode="url"
              autocapitalize="none"
              spellcheck="false"
              pattern="https?://.*"
              title="仅支持以 http:// 或 https:// 开头的网址"
              placeholder="https://" /></label
          ><label
            >一句笔记<textarea
              v-model="newBookmark.note"
              rows="3"
              placeholder="为什么想读它？"
            ></textarea></label
          ><button class="dialog-submit" type="submit">保存到拾光</button>
        </form>
      </div></transition
    >
    <transition name="toast"
      ><div v-if="showToast" class="save-toast">✓ 已收藏，留给未来慢慢读</div></transition
    >
  </div>
</template>

<style scoped>
.shiguang-shell {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 264px minmax(620px, 1fr) 320px;
  background: #fbfaf6;
  color: #1f2921;
}
.reading-sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  padding: 42px 20px 26px;
  border-right: 1px solid #dedfd7;
  display: flex;
  flex-direction: column;
  background: #f7f6f1;
}
.brand-block {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 0 8px 34px;
}
.brand-mark {
  width: 30px;
  height: 38px;
  color: #315f40;
}
.brand-mark svg {
  width: 100%;
  height: 100%;
  fill: currentColor;
}
.brand-block strong {
  display: block;
  font-family: var(--font-editorial);
  font-size: 30px;
  line-height: 1;
  letter-spacing: 0.08em;
}
.brand-block span:not(.brand-mark) {
  display: block;
  margin-top: 8px;
  color: #7a8078;
  font-size: 11px;
  letter-spacing: 0.05em;
  white-space: nowrap;
}
.side-navigation {
  display: grid;
  gap: 4px;
}
.side-navigation a,
.collection-block a {
  display: flex;
  align-items: center;
  gap: 13px;
  min-height: 46px;
  padding: 0 14px;
  color: #353d36;
  border-radius: 9px;
  font-size: 14px;
  text-decoration: none;
  transition: 0.18s ease;
}
.side-navigation a span {
  width: 20px;
  font-family: var(--font-ui);
  font-size: 20px;
  text-align: center;
}
.side-navigation a:hover,
.side-navigation a.is-active {
  background: #e9eee7;
  color: #2b5738;
}
.collection-block {
  margin-top: 28px;
  padding-top: 22px;
  border-top: 1px solid #dedfd7;
}
.collection-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 12px 10px;
  color: #7a8078;
  font-size: 12px;
}
.collection-heading button {
  border: 0;
  background: transparent;
  color: #536157;
  font-size: 20px;
  cursor: pointer;
}
.collection-block a {
  min-height: 40px;
  padding-left: 14px;
}
.collection-block a:hover {
  color: #2b5738;
  background: #f0f1eb;
}
.sidebar-note {
  margin-top: auto;
  padding: 22px 8px 0;
  border-top: 1px solid #dedfd7;
  color: #8a8c84;
  font-family: var(--font-editorial);
  font-size: 12px;
  letter-spacing: 0.12em;
}
.reading-main {
  min-width: 0;
  padding: 42px 38px 72px;
  overflow: hidden;
}
.top-tools {
  display: flex;
  gap: 14px;
  align-items: center;
}
.search-field {
  height: 44px;
  flex: 1;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 15px;
  border: 1px solid #e0e1da;
  border-radius: 8px;
  background: #f6f5f0;
  color: #637067;
}
.search-field span {
  font-size: 24px;
  transform: rotate(-20deg);
}
.search-field input {
  width: 100%;
  border: 0;
  outline: 0;
  background: transparent;
  color: #273029;
  font: 13px var(--font-ui);
}
.search-field input::placeholder {
  color: #92968f;
}
.add-button {
  height: 44px;
  padding: 0 20px;
  border: 0;
  border-radius: 8px;
  background: #ba4435;
  color: #fff;
  font: 600 13px var(--font-ui);
  cursor: pointer;
  box-shadow: 0 5px 14px rgba(139, 55, 43, 0.12);
  transition: 0.18s ease;
}
.add-button:hover {
  background: #a93a2d;
  transform: translateY(-1px);
}
.intro-section {
  padding: 38px 0 28px;
}
.intro-section h1 {
  margin: 0;
  font: 700 clamp(34px, 4vw, 50px) / 1.15 var(--font-editorial);
  letter-spacing: 0.04em;
  color: #151b16;
}
.intro-section p {
  margin: 12px 0 0;
  color: #757b75;
  font: 15px/1.7 var(--font-editorial);
  letter-spacing: 0.04em;
}
.filter-row {
  display: flex;
  align-items: center;
  gap: 12px;
  padding-bottom: 30px;
}
.filter-row button {
  min-width: 104px;
  height: 42px;
  padding: 0 18px;
  border: 0;
  border-radius: 8px;
  background: #f1f1ec;
  color: #626861;
  font: 13px var(--font-ui);
  cursor: pointer;
  transition: 0.18s ease;
}
.filter-row button.is-active {
  background: #315f40;
  color: #fff;
}
.timeline-section {
  position: relative;
  margin-left: 5px;
  padding-left: 33px;
}
.timeline-section::before {
  content: '';
  position: absolute;
  left: 5px;
  top: 12px;
  bottom: -12px;
  width: 1px;
  background: #a9b9aa;
}
.section-heading {
  position: relative;
  display: flex;
  align-items: center;
  gap: 12px;
  min-height: 38px;
}
.section-heading h2 {
  margin: 0;
  font: 700 19px var(--font-editorial);
  letter-spacing: 0.03em;
}
.thread-marker {
  position: absolute;
  left: -33px;
  z-index: 1;
  width: 12px;
  height: 12px;
  border: 1.5px solid #315f40;
  background: #fbfaf6;
  border-radius: 2px;
}
.thread-marker.is-solid {
  background: #315f40;
}
.result-count {
  color: #8b9089;
  font-size: 11px;
}
.section-more {
  display: none;
  margin-left: auto;
  border: 0;
  background: transparent;
  color: #315f40;
  font: 600 11px var(--font-ui);
}
.continue-row {
  margin: 9px 0 28px;
  min-height: 126px;
  display: grid;
  grid-template-columns: 66px minmax(0, 1fr) 150px;
  align-items: center;
  gap: 18px;
  padding: 18px 20px;
  border: 1px solid #dfe1da;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.42);
}
.bookmark-thumb {
  width: 62px;
  height: 62px;
  display: grid;
  place-items: center;
  border-radius: 7px;
  background: #e9efe8;
  color: #315f40;
  font-size: 24px;
}
.continue-copy h3 {
  margin: 0 0 5px;
  font: 700 15px/1.45 var(--font-editorial);
}
.item-meta {
  margin: 0;
  color: #92968f;
  font-size: 11px;
}
.item-excerpt {
  margin: 7px 0 0;
  overflow: hidden;
  color: #777d76;
  font: 12px/1.55 var(--font-editorial);
  white-space: nowrap;
  text-overflow: ellipsis;
}
.reading-progress {
  display: grid;
  gap: 10px;
  justify-items: stretch;
}
.reading-progress button {
  border: 0;
  background: transparent;
  color: #315f40;
  font: 600 12px var(--font-ui);
  text-align: right;
  cursor: pointer;
}
.reading-progress div {
  height: 5px;
  overflow: hidden;
  border-radius: 6px;
  background: #e5e7e1;
}
.reading-progress div span {
  display: block;
  height: 100%;
  border-radius: inherit;
  background: #315f40;
}
.reading-progress small {
  color: #848a83;
  font-size: 10px;
  text-align: right;
}
.recent-section::before {
  bottom: 30px;
}
.bookmark-list {
  margin-top: 5px;
}
.bookmark-row {
  position: relative;
  min-height: 112px;
  display: grid;
  grid-template-columns: 64px minmax(0, 1fr) 196px;
  align-items: center;
  gap: 18px;
  padding: 17px 14px;
  border-bottom: 1px solid #e2e2dc;
  transition: 0.18s ease;
}
.bookmark-row:hover {
  background: #f1f3ee;
}
.bookmark-row > .thread-marker {
  left: -33px;
}
.bookmark-row .bookmark-thumb {
  width: 58px;
  height: 58px;
}
.thumb-leaf {
  background: #eaf0e8;
  font-family: var(--font-editorial);
  font-size: 30px;
}
.thumb-link {
  background: #f0eee8;
}
.thumb-book {
  background: #e9eeeb;
}
.bookmark-copy {
  min-width: 0;
}
.bookmark-copy > a,
.bookmark-copy > .bookmark-title {
  display: block;
  overflow: hidden;
  color: #1d251f;
  font: 700 15px/1.45 var(--font-editorial);
  text-decoration: none;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.bookmark-copy > a:hover {
  color: #315f40;
}
.bookmark-state {
  align-self: stretch;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: flex-end;
  padding: 2px 0;
}
.tag-line {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 5px;
}
.tag-line span {
  padding: 4px 7px;
  border-radius: 4px;
  background: #f0f0eb;
  color: #7c827b;
  font-size: 9px;
}
.bookmark-state button {
  display: flex;
  align-items: center;
  gap: 7px;
  border: 0;
  background: transparent;
  color: #58625a;
  font: 11px var(--font-ui);
  cursor: pointer;
}
.state-dot {
  width: 18px;
  height: 18px;
  display: grid;
  place-items: center;
  border: 1.5px solid #768078;
  border-radius: 50%;
  font-size: 10px;
}
.state-dot.is-read {
  border-color: #315f40;
  background: #315f40;
  color: #fff;
}
.empty-state {
  padding: 80px 16px;
  color: #8a8f88;
  font: 14px var(--font-editorial);
  text-align: center;
}
.insight-rail {
  position: sticky;
  top: 0;
  height: 100vh;
  padding: 42px 28px 28px;
  border-left: 1px solid #e1e1da;
  background: #fdfcf8;
  display: flex;
  flex-direction: column;
}
.rail-motto {
  padding: 5px 0 34px 16px;
  border-left: 1px solid #d7d8d0;
  color: #787d77;
  font: 12px/1.8 var(--font-editorial);
  letter-spacing: 0.12em;
}
.quote-panel {
  padding: 24px 18px 22px;
  border: 1px solid #e3e3dc;
  background: #fffefa;
}
.quote-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.quote-heading h2 {
  margin: 0;
  font: 700 20px var(--font-editorial);
}
.quote-heading button {
  border: 0;
  background: transparent;
  color: #6b716b;
  font: 11px var(--font-ui);
  cursor: pointer;
}
.quote-panel blockquote {
  margin: 28px 0 14px;
  padding-left: 14px;
  border-left: 3px solid #315f40;
  color: #303832;
  font: 15px/1.85 var(--font-editorial);
}
.quote-panel cite {
  display: block;
  color: #737972;
  font: normal 11px var(--font-editorial);
  text-align: center;
}
.thought-button {
  width: 100%;
  height: 45px;
  margin-top: 28px;
  border: 0;
  border-radius: 6px;
  background: #edf1eb;
  color: #315f40;
  font: 600 12px var(--font-ui);
  cursor: pointer;
}
.rail-signature {
  margin-top: auto;
  color: #848982;
  text-align: center;
}
.rail-signature span {
  display: block;
  font-size: 46px;
  color: #718776;
}
.rail-signature p {
  font: 12px/2 var(--font-editorial);
  letter-spacing: 0.08em;
}
.mobile-header,
.mobile-navigation {
  display: none;
}
.dialog-backdrop {
  position: fixed;
  inset: 0;
  z-index: 50;
  display: grid;
  place-items: center;
  padding: 20px;
  background: rgba(24, 30, 25, 0.42);
}
.add-dialog {
  position: relative;
  width: min(460px, 100%);
  padding: 32px;
  border: 1px solid #d9dbd3;
  border-radius: 14px;
  background: #fffefa;
  box-shadow: 0 22px 70px rgba(31, 41, 33, 0.18);
}
.add-dialog h2 {
  margin: 0;
  font: 700 28px var(--font-editorial);
}
.add-dialog > p {
  margin: 7px 0 24px;
  color: #777d76;
  font: 13px var(--font-editorial);
}
.add-dialog > .form-error {
  margin: -9px 0 16px;
  padding: 9px 10px;
  border-radius: 6px;
  background: #fce9e5;
  color: #9b3326;
  font: 12px/1.5 var(--font-ui);
}
.add-dialog label {
  display: grid;
  gap: 7px;
  margin-top: 15px;
  color: #555e57;
  font: 600 11px var(--font-ui);
}
.add-dialog input,
.add-dialog textarea {
  width: 100%;
  padding: 11px 12px;
  border: 1px solid #d9dbd3;
  border-radius: 7px;
  outline: none;
  background: #fbfaf6;
  color: #273029;
  font: 13px/1.5 var(--font-ui);
}
.add-dialog input:focus,
.add-dialog textarea:focus {
  border-color: #6f8d75;
  box-shadow: 0 0 0 3px rgba(49, 95, 64, 0.08);
}
.dialog-close {
  position: absolute;
  top: 15px;
  right: 16px;
  border: 0;
  background: transparent;
  color: #7c827b;
  font-size: 24px;
  cursor: pointer;
}
.dialog-submit {
  width: 100%;
  height: 44px;
  margin-top: 22px;
  border: 0;
  border-radius: 7px;
  background: #315f40;
  color: #fff;
  font: 600 13px var(--font-ui);
  cursor: pointer;
}
.save-toast {
  position: fixed;
  z-index: 60;
  left: 50%;
  bottom: 28px;
  transform: translateX(-50%);
  padding: 12px 18px;
  border-radius: 8px;
  background: #263d2d;
  color: #fff;
  font: 12px var(--font-ui);
  box-shadow: 0 10px 30px rgba(32, 48, 38, 0.2);
}
.fade-enter-active,
.fade-leave-active,
.toast-enter-active,
.toast-leave-active {
  transition: 0.2s ease;
}
.fade-enter-from,
.fade-leave-to,
.toast-enter-from,
.toast-leave-to {
  opacity: 0;
}
@media (max-width: 1180px) {
  .shiguang-shell {
    grid-template-columns: 220px minmax(0, 1fr);
  }
  .insight-rail {
    display: none;
  }
}
@media (max-width: 767px) {
  .shiguang-shell {
    display: block;
    padding: 170px 0 78px;
  }
  .reading-sidebar,
  .top-tools .add-button,
  .insight-rail {
    display: none;
  }
  .mobile-header {
    position: absolute;
    inset: 0 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 28px 20px 20px;
  }
  .mobile-header strong {
    display: block;
    font: 700 32px var(--font-editorial);
    letter-spacing: 0.08em;
  }
  .mobile-header span {
    display: block;
    margin-top: 3px;
    color: #858a83;
    font: 11px var(--font-editorial);
  }
  .mobile-header button {
    height: 40px;
    padding: 0 15px;
    border: 1px solid #ba4435;
    border-radius: 22px;
    background: transparent;
    color: #ba4435;
    font: 600 12px var(--font-ui);
  }
  .reading-main {
    padding: 0 18px 30px;
  }
  .top-tools {
    position: absolute;
    top: 100px;
    left: 18px;
    right: 18px;
  }
  .search-field {
    height: 48px;
    border: 0;
    border-radius: 26px;
    background: #f0f0ec;
  }
  .intro-section {
    padding: 24px 0 22px;
  }
  .intro-section h1 {
    font-size: clamp(29px, 9vw, 39px);
    line-height: 1.25;
    letter-spacing: 0.02em;
  }
  .intro-section p {
    margin-top: 8px;
    font-size: 13px;
  }
  .filter-row {
    gap: 8px;
    padding-bottom: 24px;
    border-bottom: 1px solid #d9dad3;
  }
  .filter-row button {
    min-width: 0;
    flex: 1;
    height: 40px;
    padding: 0 8px;
    border-radius: 20px;
    font-size: 12px;
  }
  .timeline-section {
    margin-left: 0;
    padding-left: 0;
  }
  .timeline-section::before,
  .section-heading > .thread-marker,
  .bookmark-row > .thread-marker {
    display: none;
  }
  .section-heading {
    padding: 17px 0 10px;
  }
  .section-heading h2 {
    font-size: 21px;
  }
  .result-count {
    display: none;
  }
  .section-more {
    display: block;
  }
  .continue-row {
    grid-template-columns: 58px minmax(0, 1fr);
    gap: 13px;
    min-height: 118px;
    margin: 0 0 7px;
    padding: 14px 0 20px;
    border: 0;
    border-bottom: 1px solid #dedfd7;
    border-radius: 0;
    background: transparent;
  }
  .continue-row .bookmark-thumb {
    width: 58px;
    height: 72px;
  }
  .continue-copy h3 {
    font-size: 15px;
  }
  .continue-copy .item-excerpt {
    white-space: normal;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
  }
  .reading-progress {
    grid-column: 2;
    margin-top: -6px;
  }
  .reading-progress button {
    display: none;
  }
  .bookmark-row {
    min-height: 130px;
    grid-template-columns: 68px minmax(0, 1fr);
    gap: 12px;
    padding: 18px 0;
  }
  .bookmark-row .bookmark-thumb {
    width: 68px;
    height: 86px;
    border-radius: 8px;
  }
  .bookmark-copy > a,
  .bookmark-copy > .bookmark-title {
    font-size: 16px;
    white-space: normal;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
  }
  .bookmark-copy .item-excerpt {
    white-space: normal;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
  }
  .bookmark-state {
    grid-column: 2;
    margin-top: -7px;
    flex-direction: row;
    align-items: center;
  }
  .tag-line {
    display: none;
  }
  .bookmark-state button {
    padding: 0;
  }
  .state-dot {
    width: 10px;
    height: 10px;
    border-width: 0;
    background: #758078;
  }
  .state-dot.is-read {
    background: #315f40;
    color: transparent;
  }
  .mobile-navigation {
    position: fixed;
    z-index: 40;
    inset: auto 0 0;
    height: 70px;
    display: flex;
    justify-content: space-around;
    align-items: center;
    border-top: 1px solid #d9dad3;
    background: rgba(251, 250, 246, 0.96);
    backdrop-filter: blur(10px);
  }
  .mobile-navigation a {
    width: 25%;
    display: grid;
    gap: 3px;
    color: #737a73;
    font: 19px var(--font-ui);
    text-align: center;
    text-decoration: none;
  }
  .mobile-navigation a span {
    font-size: 10px;
  }
  .mobile-navigation a.is-active {
    color: #315f40;
  }
  .add-dialog {
    padding: 28px 22px 22px;
  }
}
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    transition: none !important;
  }
}
</style>
