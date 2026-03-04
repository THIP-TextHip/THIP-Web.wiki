<blockquote>
<p>대상: 검색 유입 최적화</p>
<p>스택: React 19 + Vite + React Router v7 + Vercel (CSR SPA)</p>
</blockquote>
<hr>
<h2><strong>도입 배경</strong></h2>
<p>GA 지표를 분석한 결과, 웹은 이미 앱 대비 약 3.5배 이상의 활성 사용자를 확보하고 있었다. 다만 이는 iOS 앱 부재로 인한 이탈 흡수 효과가 크게 작용한 결과로, 웹이 독자적인 검색 유입 채널로 기능하고 있다고 보기는 어려웠다.</p>
<p>행동 지표를 보면 웹 사용자의 패턴은 <strong>탐색·정보 확인 중심</strong>이었다. 페이지 조회수는 높고 스크롤 이벤트도 활발하지만, 평균 참여 시간은 앱보다 짧다. 방문자의 절반은 신규였으며, <code>/feed</code>, <code>/group</code>, <code>/search</code> 순으로 트래픽이 집중됐다.</p>
<p>특히 책 검색 페이지(<code>/search</code>)와 모임 상세 페이지(<code>/group/detail</code>)는 탐색 비중이 높아, <strong>외부에서 유입된 사용자가 도서·모임 정보를 확인하는 경로</strong>로 이미 활용되고 있었다. 이 유입을 능동적으로 만들려면 구글 검색에서 THIP 페이지가 직접 노출돼야 한다.</p>
<pre><code>구글 &quot;채식주의자 독서모임&quot; 검색
↓
/search/book/9791190966207 인덱싱
↓
title: &quot;THIP, 독서를 기록하는 가장 힙한 방법&quot; ← 책 제목과 무관
description: &quot;커뮤니티형 독서 기록 플랫폼 띱입니다.&quot; ← 책 정보 없음
↓
검색 결과 노출 누락 또는 클릭율 낮음
</code></pre>
<p>이를 해결하기 위해 <code>react-helmet-async</code>를 도입해 페이지별 동적 메타태그를 적용하고, <code>sitemap.xml</code>·<code>robots.txt</code>를 병행 구성했다.</p>
<hr>
<h2><strong>해결 방법: <code>react-helmet-async</code> 도입</strong></h2>
<h3><strong>왜 이 방법을 선택했는가</strong></h3>
<p>구글봇은 헤드리스 크롬 기반으로 JS를 실행한다. 즉 React가 <code>document.title</code>이나 <code>&lt;meta&gt;</code>를 동적으로 변경해도 구글봇이 그 결과를 읽을 수 있다. <code>react-helmet-async</code>는 React 컴포넌트 안에서 <code>&lt;head&gt;</code> 내용을 선언적으로 관리하는 라이브러리로, <strong>기존 CSR 구조를 전혀 바꾸지 않고</strong> 동적 메타태그를 적용할 수 있다.</p>
<pre><code>SearchBook 컴포넌트 렌더링
↓
API에서 책 제목·저자 로드 완료
↓
&lt;Helmet&gt; 컴포넌트가 document.head를 직접 수정
↓

&lt;title&gt;채식주의자 - THIP 독서 커뮤니티&lt;/title&gt;
&lt;meta name=&quot;description&quot; content=&quot;한강 저 | 독서모임 3개 모집 중&quot; /&gt;
        ↓
구글봇이 JS 실행 후 위 태그를 읽어 인덱싱
</code></pre>
<h3><strong>구현 내용</strong></h3>
<p><code>react-helmet-async</code> 설치 후, <code>main.tsx</code>에 <code>HelmetProvider</code>를 추가해 앱 전체에서 <code>&lt;Helmet&gt;</code>을 사용할 수 있도록 했다.</p>
<p><code>title</code>과 <code>description</code>을 받아 <code>&lt;head&gt;</code>에 주입하는 공통 컴포넌트 <code>SEOHead</code>를 만들었다. 기본값을 내장해 props가 없을 때도 기존 메타태그가 유지된다.</p>
<pre><code class="language-tsx">// src/components/common/SEOHead.tsx
const DEFAULT_TITLE = 'THIP, 독서를 기록하는 가장 힙한 방법';
const DEFAULT_DESC = '커뮤니티형 독서 기록 플랫폼 THIP';

const SEOHead = ({ title, description }: SEOHeadProps) =&gt; {
  const fullTitle = title ? `${title} - THIP` : DEFAULT_TITLE;
  return (
    &lt;Helmet&gt;
      &lt;title&gt;{fullTitle}&lt;/title&gt;
      &lt;meta name=&quot;description&quot; content={description ?? DEFAULT_DESC} /&gt;
    &lt;/Helmet&gt;
  );
};
</code></pre>
<p><code>SearchBook.tsx</code>에는 API 응답의 <code>bookDetail.title</code>과 <code>bookDetail.authorName</code>을 그대로 활용해 <code>SEOHead</code>를 적용했다. <code>bookDetail</code>이 null인 로딩 중에는 기본값이 유지된다.</p>
<pre><code class="language-tsx">// src/pages/searchBook/SearchBook.tsx
{
  bookDetail &amp;&amp; (
    &lt;SEOHead
      title={bookDetail.title}
      description={`${bookDetail.authorName} 저 | THIP에서 독서모임과 독후감을 만나보세요.`}
    /&gt;
  );
}
</code></pre>
<p><code>GroupDetail.tsx</code>에는 <code>roomData.roomName</code>과 <code>roomData.bookTitle</code>을 활용했다.</p>
<pre><code class="language-tsx">// src/pages/groupDetail/GroupDetail.tsx
&lt;SEOHead
  title={roomData.roomName}
  description={`${roomData.bookTitle} 독서모임 | THIP에서 함께 읽어요.`}
/&gt;
</code></pre>
<p>적용 우선순위는 다음과 같다.</p>
<pre><code>1순위 /search/book/:isbn 책 제목·저자 → 구글 검색 직접 연결
2순위 /group/detail/:roomId 모임명·책 제목
3순위 /feed/:feedId 독후감 콘텐츠 롱테일 키워드
</code></pre>
<h3><strong>보조 작업 — <code>sitemap.xml</code> + <code>robots.txt</code></strong></h3>
<p><code>react-helmet-async</code>만으로는 구글이 책 페이지들을 발견하는 데 시간이 오래 걸리므로, <code>public/robots.txt</code>와 <code>public/sitemap.xml</code>을 함께 추가했다. 배포 후 Google Search Console에 sitemap을 제출하면 구글의 인덱싱 속도가 단축된다.</p>
<p><code>robots.txt</code>는 크롤러가 접근해야 할 경로와 차단할 경로를 명시했다.</p>
<pre><code>User-agent: *
Allow: /search/book/
Allow: /group/detail/
Allow: /feed/
Disallow: /mypage
Disallow: /signup
Disallow: /memory/
Sitemap: &lt;https://thip.co.kr/sitemap.xml&gt;
</code></pre>
<p><code>sitemap.xml</code>은 정적으로 접근 가능한 주요 경로만 포함했다.</p>
<pre><code class="language-xml">&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;urlset xmlns=&quot;&lt;http://www.sitemaps.org/schemas/sitemap/0.9&gt;&quot;&gt;
  &lt;url&gt;
    &lt;loc&gt;&lt;https://thip.co.kr/&gt;&lt;/loc&gt;
    &lt;priority&gt;1.0&lt;/priority&gt;
  &lt;/url&gt;
  &lt;url&gt;
    &lt;loc&gt;&lt;https://thip.co.kr/feed&gt;&lt;/loc&gt;
    &lt;priority&gt;0.8&lt;/priority&gt;
  &lt;/url&gt;
  &lt;url&gt;
    &lt;loc&gt;&lt;https://thip.co.kr/group&gt;&lt;/loc&gt;
    &lt;priority&gt;0.8&lt;/priority&gt;
  &lt;/url&gt;
&lt;/urlset&gt;
</code></pre>
<blockquote>
<p>책 페이지(<code>/search/book/:isbn</code>)는 ISBN 수가 수천 개 이상이 될 수 있으므로, 빌드 시 API를 호출해 동적으로 sitemap을 생성하는 스크립트 추가를 중장기적으로 검토할 수 있다.</p>
</blockquote>
<hr>
<h2><strong>고민했던 다른 방안들</strong></h2>
<h3><strong><code>vite-plugin-ssg</code> (빌드 타임 정적 HTML 생성)</strong></h3>
<p>빌드 시 각 라우트에 대해 HTML 파일을 미리 생성해 두는 방식. JS 실행 없이 HTML 자체에 메타태그가 담겨 있어 모든 크롤러가 즉시 읽을 수 있다.</p>
<pre><code>빌드 시
/search/book/9791190966207.html → &lt;title&gt;채식주의자 - THIP&lt;/title&gt; 포함
/search/book/9791163032191.html → &lt;title&gt;불편한 편의점 - THIP&lt;/title&gt; 포함
...
Vercel에 정적 파일로 배포
↓
크롤러 요청 → JS 없이 HTML 직접 읽음 → 즉시 인덱싱
</code></pre>
<p><strong>채택하지 않은 이유:</strong> THIP의 책 페이지는 ISBN 기반으로 수천 개 이상이 될 수 있고 새 책이 지속적으로 추가되는 구조다. 모든 책에 대해 빌드 시 HTML을 미리 생성하는 방식은 빌드 비용 급증·실시간 데이터 미반영·재빌드 의존성 등의 문제로 <strong>현재 서비스 구조에 적절하지 않다고 판단했다.</strong></p>

항목 | 내용
-- | --
구현 난이도 | 높음 (React Router v7 구조 충돌)
빌드 시간 | 책 수천 권 × HTML 생성으로 수 분 이상 소요
실시간 데이터 | 모집 인원·마감일 등 빌드 시점 고정


<hr>
<h2><strong>결과 및 아쉬운 점</strong></h2>
<h3><strong>결과</strong></h3>
<p><code>react-helmet-async</code> + <code>sitemap.xml</code> + <code>robots.txt</code> 적용으로:</p>
<ul>
<li><code>/search/book/:isbn</code>, <code>/group/detail/:roomId</code> 등 주요 페이지에 책 제목·저자 기반 동적 title/description 주입</li>
<li>Google Search Console에 sitemap 제출로 구글의 책 페이지 발견 속도 단축</li>
<li>기존 코드 변경 최소화로 빠른 배포 가능</li>
</ul>
<h3><strong>아쉬운 점 — 네이버 검색 미지원</strong></h3>
<p><code>react-helmet-async</code>는 <strong>검색 크롤러가 JS를 실행하는 환경을 전제</strong>로 동작한다. 구글봇은 헤드리스 크롬으로 JS를 실행하지만, <strong>네이버봇(Yeti)은 JS 실행이 불안정</strong>해 동적으로 주입된 태그를 읽지 못할 수 있다. 즉 현재 구현으로는 네이버 검색 유입을 기대하기 어렵다.</p>
<p>이를 근본적으로 해결하려면 <strong>SSR(Server-Side Rendering) 도입</strong>이 필요하다. SSR 환경에서는 서버가 요청마다 책 API를 호출해 완성된 HTML을 반환하므로, 모든 크롤러가 JS 실행 없이 메타태그를 즉시 읽을 수 있다. 현재 스택에서 SSR을 적용하려면 <strong>Next.js 마이그레이션이 가장 현실적인 경로</strong>이며, 향후 네이버 검색 유입까지 필요해지는 시점에 재검토할 예정이다.</p>
<!-- notionvc: 399d8774-8b37-4b2c-b6cb-ae6200f48205 -->