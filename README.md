
[hodu-archive-final.html](https://github.com/user-attachments/files/25057157/hodu-archive-final.html)
jwk<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HODU ARCHIVE</title>
    <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" />
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --bg: #ffffff;
            --text: #000000;
            --border: #000000;
            --accent: #DBFFCD;
            --gray: #666666;
        }

        body {
            font-family: "Pretendard Variable", Pretendard, sans-serif;
            background: var(--bg);
            color: var(--text);
            line-height: 1.5;
            cursor: url('cursor-default.png') 16 16, auto;
        }

        /* Header */
        header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            background: var(--bg);
            border-bottom: 1px solid var(--border);
            z-index: 1000;
        }

        .header-content {
            max-width: 1400px;
            margin: 0 auto;
            padding: 1.5rem 3rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo-image {
            height: 105px;
            width: auto;
        }

        nav {
            display: flex;
            gap: 3rem;
        }

        .nav-link {
            font-size: 0.95rem;
            font-weight: 400;
            color: var(--text);
            text-decoration: none;
            letter-spacing: -0.01em;
            transition: opacity 0.3s ease;
            cursor: url('cursor-hover.png') 16 16, pointer;
        }

        .nav-link:hover {
            opacity: 0.5;
        }

        .nav-link.active {
            font-weight: 600;
        }

        /* Main Container */
        .page {
            display: none;
            padding-top: 80px;
        }

        .page.active {
            display: block;
        }

        /* Home Page */
        .home-container {
            max-width: 600px;
            margin: 0 auto;
            padding: 4rem 2rem;
            min-height: calc(100vh - 80px);
        }

        .profile-section {
            text-align: center;
            margin-bottom: 3rem;
            padding-bottom: 3rem;
            border-bottom: 1px solid #e0e0e0;
        }

        .profile-image {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            margin-bottom: 1.5rem;
            border: 2px solid var(--border);
        }

        .profile-name {
            font-size: 1.8rem;
            font-weight: 600;
            margin-bottom: 1rem;
            letter-spacing: -0.02em;
        }

        .profile-bio {
            font-size: 0.95rem;
            font-weight: 300;
            color: var(--gray);
            line-height: 1.6;
        }

        /* Links */
        .links-section {
            margin-bottom: 3rem;
        }

        .link-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 1.2rem 1.5rem;
            margin-bottom: 1rem;
            border: 1px solid var(--border);
            text-decoration: none;
            color: var(--text);
            transition: all 0.3s ease;
            background: var(--bg);
            cursor: url('cursor-hover.png') 16 16, pointer;
        }

        .link-item:hover {
            background: var(--accent);
            transform: translateY(-2px);
        }

        .link-item.clicked {
            background: var(--accent);
        }

        .link-item.featured {
            padding: 1.8rem 2rem;
            border: 2px solid var(--border);
        }

        .link-icon {
            width: 32px;
            height: 32px;
            flex-shrink: 0;
        }

        .link-item.featured .link-icon {
            width: 50px;
            height: 50px;
        }

        .link-content {
            flex: 1;
        }

        .link-title {
            font-size: 1rem;
            font-weight: 600;
            margin-bottom: 0.3rem;
            letter-spacing: -0.01em;
        }

        .link-item.featured .link-title {
            font-size: 1.3rem;
        }

        .link-description {
            font-size: 0.875rem;
            font-weight: 300;
            color: var(--gray);
        }

        /* Content Pages */
        .content-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 6rem 3rem 4rem;
        }

        .page-title {
            font-size: clamp(2.5rem, 5vw, 4rem);
            font-weight: 600;
            letter-spacing: -0.02em;
            margin-bottom: 3rem;
            padding-bottom: 2rem;
            border-bottom: 1px solid var(--border);
        }

        .content-section {
            margin-bottom: 4rem;
        }

        .section-title {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            letter-spacing: -0.01em;
        }

        .section-text {
            font-size: 1rem;
            font-weight: 300;
            line-height: 1.8;
            color: var(--gray);
            margin-bottom: 1rem;
        }

        .content-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin: 2rem 0;
        }

        .content-card {
            padding: 2rem;
            border: 1px solid var(--border);
            background: var(--bg);
            transition: all 0.3s ease;
        }

        .content-card:hover {
            background: #fafafa;
        }

        .card-title {
            font-size: 1.125rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
        }

        .card-text {
            font-size: 0.875rem;
            font-weight: 300;
            color: var(--gray);
            line-height: 1.6;
        }

        /* Newsletter Section */
        .newsletter-section {
            text-align: center;
            padding: 6rem 3rem;
            border-top: 1px solid var(--border);
            margin-top: 4rem;
        }

        .newsletter-logo {
            height: 60px;
            width: auto;
            margin-bottom: 2rem;
        }

        .newsletter-title {
            font-size: 2rem;
            font-weight: 600;
            letter-spacing: -0.02em;
            margin-bottom: 1rem;
        }

        .newsletter-text {
            font-size: 1rem;
            font-weight: 300;
            color: var(--gray);
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .newsletter-btn {
            display: inline-block;
            padding: 1rem 3rem;
            background: var(--text);
            color: var(--bg);
            text-decoration: none;
            font-weight: 500;
            font-size: 1rem;
            letter-spacing: 0.05em;
            border: 1px solid var(--text);
            transition: all 0.3s ease;
            cursor: url('cursor-hover.png') 16 16, pointer;
        }

        .newsletter-btn:hover {
            background: var(--bg);
            color: var(--text);
        }

        /* Footer */
        footer {
            padding: 2rem 3rem;
            text-align: center;
            border-top: 1px solid var(--border);
        }

        .footer-text {
            font-size: 0.875rem;
            font-weight: 300;
            color: var(--gray);
        }

        /* Instagram Feed */
        .instagram-feed {
            margin-top: 3rem;
            padding-top: 3rem;
            border-top: 1px solid #e0e0e0;
        }

        .feed-title {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
        }
        .feed-desc {
            font-size: 0.9rem;
            color: var(--gray);
            margin-bottom: 1.5rem;
            text-align: center;
        }

        .feed-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1rem;
        }

        .feed-item {
            aspect-ratio: 1;
            overflow: hidden;
            border: 1px solid #e0e0e0;
            cursor: url('cursor-hover.png') 16 16, pointer;
        }

        .feed-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.3s ease;
        }

        .feed-item:hover img {
            transform: scale(1.05);
        }

        .feed-more {
            text-align: center;
            margin-top: 1.5rem;
            font-size: 0.9rem;
        }
        .feed-more a {
            color: var(--text);
            text-decoration: underline;
        }

        /* 인스타그램 임베드가 정사각형 칸에 맞게 보이도록 */
        .feed-item blockquote {
            margin: 0 !important;
            min-height: 100%;
        }
        .feed-item iframe {
            max-width: 100% !important;
        }

        /* Mobile Menu */
        .mobile-menu-btn {
            display: none;
            font-size: 1.5rem;
            background: none;
            border: none;
            cursor: url('cursor-hover.png') 16 16, pointer;
            padding: 0.5rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .header-content {
                padding: 1.5rem 2rem;
            }

            .logo-image {
                height: 84px;
            }

            nav {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                right: 0;
                background: var(--bg);
                border-bottom: 1px solid var(--border);
                flex-direction: column;
                gap: 0;
            }

            nav.active {
                display: flex;
            }

            .nav-link {
                padding: 1.5rem 2rem;
                border-bottom: 1px solid #e0e0e0;
            }

            .mobile-menu-btn {
                display: block;
            }

            .home-container,
            .content-container {
                padding: 3rem 2rem;
            }

            .content-grid {
                grid-template-columns: 1fr;
            }

            .feed-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="header-content">
            <img src="로고.png" alt="HODU ARCHIVE" class="logo-image">
            <nav id="nav">
                <a class="nav-link active" data-page="home">Home</a>
                <a class="nav-link" data-page="news">News</a>
                <a class="nav-link" data-page="reviews">Reviews</a>
                <a class="nav-link" data-page="about">About</a>
            </nav>
            <button class="mobile-menu-btn" id="mobile-menu-btn">☰</button>
        </div>
    </header>

    <!-- Home Page -->
    <div class="page active" id="home">
        <div class="home-container">
            <div class="profile-section">
                <img src="프로필이미지.png" alt="호두아카이브" class="profile-image">
                <h1 class="profile-name">@hodu.archive</h1>
                <p class="profile-bio">
                    국외 힙합 / 알앤비 바닥 돌아가는 얘기. 날것 그대로.
                </p>
            </div>

            <div class="links-section">
                <a href="https://page.stibee.com/subscriptions/400551" class="link-item featured" target="_blank" rel="noopener noreferrer">
                    <img src="호두레터로고.png" alt="호두레터" class="link-icon">
                    <div class="link-content">
                        <div class="link-title">好逗letter • 호두레터 구독</div>
                        <div class="link-description">매주 10곡의 소중한 노래가 추천사와 함께</div>
                    </div>
                </a>

                <a href="https://youtube.com/@호두아카이브" class="link-item" target="_blank" rel="noopener noreferrer">
                    <svg class="link-icon" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/>
                    </svg>
                    <div class="link-content">
                        <div class="link-title">호두아카이브 (유튜브)</div>
                        <div class="link-description">흑인음악 바닥 돌아가는 얘기. 날것 그대로.</div>
                    </div>
                </a>

                <a href="https://instagram.com/hodu.archive" class="link-item" target="_blank" rel="noopener noreferrer">
                    <svg class="link-icon" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
                    </svg>
                    <div class="link-content">
                        <div class="link-title">호두아카이브 (인스타그램)</div>
                        <div class="link-description">매일 업데이트되는 힙합 뉴스</div>
                    </div>
                </a>

                <a href="https://www.youtube.com/@스노비" class="link-item" target="_blank" rel="noopener noreferrer">
                    <svg class="link-icon" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/>
                    </svg>
                    <div class="link-content">
                        <div class="link-title">스노비 (유튜브)</div>
                        <div class="link-description">주인장 취향 기반 국외 힙합 + 기타 장르 큐레이션</div>
                    </div>
                </a>

                <a href="https://music.apple.com/profile/snobbi" class="link-item" target="_blank" rel="noopener noreferrer">
                    <svg class="link-icon" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M23.994 6.124a9.23 9.23 0 0 0-.24-2.19c-.317-1.31-1.062-2.31-2.18-3.043a5.022 5.022 0 0 0-1.595-.706 10.495 10.495 0 0 0-2.013-.24C16.532-.001 14.832 0 12.01 0H11.99c-2.818 0-4.516-.001-5.948.005-.504.002-1.01.052-1.506.15-.825.165-1.577.523-2.149 1.118-.682.71-1.113 1.587-1.304 2.564a8.558 8.558 0 0 0-.175 1.77C1.009 6.62 1.004 8.319 1 11.141v.717c.002 2.822.009 4.523.012 5.956.004.504.052 1.01.15 1.507.165.825.522 1.576 1.117 2.148.71.682 1.588 1.113 2.565 1.304a8.558 8.558 0 0 0 1.77.175c1.012.009 2.71.012 5.532.016h.717c2.822-.002 4.52-.009 5.955-.012.504-.004 1.01-.052 1.507-.15.825-.165 1.576-.522 2.148-1.117.682-.71 1.113-1.588 1.304-2.565.098-.49.146-.995.175-1.77.009-1.013.012-2.71.016-5.532v-.717c-.002-2.822-.009-4.52-.012-5.955zM12 18.519c-3.615 0-6.53-2.916-6.53-6.53 0-3.615 2.915-6.53 6.53-6.53 3.614 0 6.53 2.915 6.53 6.53 0 3.614-2.916 6.53-6.53 6.53zm6.53-11.756c-.86 0-1.555-.695-1.555-1.555 0-.86.695-1.555 1.555-1.555s1.555.695 1.555 1.555c0 .86-.695 1.555-1.555 1.555zM15.475 12c0 1.917-1.558 3.475-3.475 3.475A3.48 3.48 0 0 1 8.525 12c0-1.917 1.558-3.475 3.475-3.475A3.48 3.48 0 0 1 15.475 12z"/>
                    </svg>
                    <div class="link-content">
                        <div class="link-title">애플뮤직 프로필</div>
                        <div class="link-description">큐레이션 플레이리스트</div>
                    </div>
                </a>

                <a href="https://open.spotify.com/user/31xtvva6s7naycyrffsqn2tipwce" class="link-item" target="_blank" rel="noopener noreferrer">
                    <svg class="link-icon" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/>
                    </svg>
                    <div class="link-content">
                        <div class="link-title">스포티파이 프로필</div>
                        <div class="link-description">큐레이션 플레이리스트</div>
                    </div>
                </a>
            </div>

            <div class="instagram-feed">
                <h3 class="feed-title">Latest from Instagram</h3>
                <p class="feed-desc">인스타그램에서 보여줄 게시물을 선택한 뒤 <strong>⋯ → 퍼가기</strong>로 복사한 코드를 아래 칸에 붙여넣으면 됩니다.</p>
                <div class="feed-grid" id="instagram-feed">
                    <div class="feed-item">
                        <!-- 인스타 게시물 → ⋯ → 퍼가기 → 나온 blockquote 코드를 이 안에 붙여넣기 -->
                    </div>
                    <div class="feed-item">
                        <!-- 두 번째 게시물 blockquote 붙여넣기 -->
                    </div>
                    <div class="feed-item">
                        <!-- 세 번째 게시물 blockquote 붙여넣기 -->
                    </div>
                </div>
                <p class="feed-more">
                    <a href="https://instagram.com/hodu.archive" target="_blank" rel="noopener noreferrer">인스타그램에서 더 보기 →</a>
                </p>
            </div>
        </div>
    </div>

    <!-- News Page -->
    <div class="page" id="news">
        <div class="content-container">
            <h1 class="page-title">Daily News</h1>
            
            <div class="content-section">
                <p class="section-text">
                    매일 업데이트되는 글로벌 힙합계 소식. 
                    새로운 음원 발매, 공연 소식, 업계 동향까지 놓치지 말아야 할 뉴스를 실시간으로 전달합니다.
                </p>
            </div>

            <div class="content-grid">
                <div class="content-card">
                    <div class="card-title">New Releases</div>
                    <div class="card-text">최신 음원 & 앨범 발매 소식</div>
                </div>
                <div class="content-card">
                    <div class="card-title">Industry News</div>
                    <div class="card-text">음악 산업 & 비즈니스 동향</div>
                </div>
                <div class="content-card">
                    <div class="card-title">Artist Updates</div>
                    <div class="card-text">주목할 아티스트 최신 소식</div>
                </div>
                <div class="content-card">
                    <div class="card-title">Performances</div>
                    <div class="card-text">투어 & 페스티벌 정보</div>
                </div>
            </div>

            <div class="newsletter-section">
                <img src="호두레터로고.png" alt="호두레터" class="newsletter-logo">
                <h2 class="newsletter-title">호두레터 구독하기</h2>
                <p class="newsletter-text">
                    매주 엄선된 힙합 뉴스와 인사이트를 이메일로 받아보세요
                </p>
                <a href="https://page.stibee.com/subscriptions/400551" 
                   class="newsletter-btn" 
                   target="_blank" 
                   rel="noopener noreferrer">
                    무료 구독
                </a>
            </div>
        </div>
    </div>

    <!-- Reviews Page -->
    <div class="page" id="reviews">
        <div class="content-container">
            <h1 class="page-title">Album Reviews</h1>
            
            <div class="content-section">
                <p class="section-text">
                    주목할 만한 신작 앨범에 대한 심층 리뷰와 분석. 
                    음악적 특징부터 문화적 맥락까지, 앨범을 더 깊이 이해할 수 있도록 도와드립니다.
                </p>
                <p class="section-text">
                    단순한 평점이 아닌, 음악이 담고 있는 메시지와 
                    아티스트의 의도를 함께 탐구합니다.
                </p>
            </div>

            <div class="content-section">
                <h3 class="section-title">Review Coverage</h3>
                <div class="content-grid">
                    <div class="content-card">
                        <div class="card-title">Musical Analysis</div>
                        <div class="card-text">프로덕션, 작곡, 사운드 분석</div>
                    </div>
                    <div class="content-card">
                        <div class="card-title">Lyrical Content</div>
                        <div class="card-text">가사의 의미와 메시지 해석</div>
                    </div>
                    <div class="content-card">
                        <div class="card-title">Cultural Context</div>
                        <div class="card-text">문화적·역사적 맥락 탐구</div>
                    </div>
                </div>
            </div>

            <div class="newsletter-section">
                <img src="호두레터로고.png" alt="호두레터" class="newsletter-logo">
                <h2 class="newsletter-title">호두레터 구독하기</h2>
                <p class="newsletter-text">
                    매주 엄선된 힙합 뉴스와 인사이트를 이메일로 받아보세요
                </p>
                <a href="https://page.stibee.com/subscriptions/400551" 
                   class="newsletter-btn" 
                   target="_blank" 
                   rel="noopener noreferrer">
                    무료 구독
                </a>
            </div>
        </div>
    </div>

    <!-- About Page -->
    <div class="page" id="about">
        <div class="content-container">
            <h1 class="page-title">About</h1>
            
            <div class="content-section">
                <h3 class="section-title">HODU ARCHIVE</h3>
                <p class="section-text">
                    호두아카이브는 글로벌 힙합 문화를 한국 팬들에게 전달하는 미디어 플랫폼입니다. 
                    매일 업데이트되는 신선한 뉴스와 깊이 있는 분석을 통해, 
                    힙합 음악의 현재와 미래를 함께 탐구합니다.
                </p>
                <p class="section-text">
                    빠른 정보 전달을 넘어, 힙합 문화의 맥락과 의미를 함께 나눕니다. 
                    신작 앨범 리뷰, 아티스트 분석, 산업 트렌드, 그리고 힙합 씬을 움직이는 
                    모든 이야기를 호두아카이브에서 만나보세요.
                </p>
            </div>

            <div class="content-section">
                <h3 class="section-title">What We Do</h3>
                <div class="content-grid">
                    <div class="content-card">
                        <div class="card-title">Daily Content</div>
                        <div class="card-text">매일 업데이트되는 글로벌 힙합 뉴스</div>
                    </div>
                    <div class="content-card">
                        <div class="card-title">In-depth Analysis</div>
                        <div class="card-text">앨범 리뷰와 문화 분석</div>
                    </div>
                    <div class="content-card">
                        <div class="card-title">Newsletter</div>
                        <div class="card-text">매주 발송되는 호두레터</div>
                    </div>
                    <div class="content-card">
                        <div class="card-title">Curation</div>
                        <div class="card-text">음악 큐레이션과 플레이리스트</div>
                    </div>
                </div>
            </div>

            <div class="content-section">
                <h3 class="section-title">Contact</h3>
                <p class="section-text">
                    Instagram: @hodu.archive<br>
                    Email: 041hodu@gmail.com
                </p>
            </div>

            <div class="newsletter-section">
                <img src="호두레터로고.png" alt="호두레터" class="newsletter-logo">
                <h2 class="newsletter-title">호두레터 구독하기</h2>
                <p class="newsletter-text">
                    매주 엄선된 힙합 뉴스와 인사이트를 이메일로 받아보세요
                </p>
                <a href="https://page.stibee.com/subscriptions/400551" 
                   class="newsletter-btn" 
                   target="_blank" 
                   rel="noopener noreferrer">
                    무료 구독
                </a>
            </div>
        </div>
    </div>

    <footer>
        <p class="footer-text">© 2024 HODU ARCHIVE</p>
    </footer>

    <script>
        // Navigation
        const navLinks = document.querySelectorAll('.nav-link');
        const pages = document.querySelectorAll('.page');
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const nav = document.getElementById('nav');

        navLinks.forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const targetPage = link.getAttribute('data-page');
                
                // Update active states
                navLinks.forEach(l => l.classList.remove('active'));
                link.classList.add('active');
                
                // Show target page
                pages.forEach(page => {
                    page.classList.remove('active');
                    if (page.id === targetPage) {
                        page.classList.add('active');
                    }
                });

                // Close mobile menu
                nav.classList.remove('active');
                
                // Scroll to top
                window.scrollTo({ top: 0, behavior: 'smooth' });
            });
        });

        // Mobile menu toggle
        mobileMenuBtn.addEventListener('click', () => {
            nav.classList.toggle('active');
        });

        // Link click effect
        const linkItems = document.querySelectorAll('.link-item');
        linkItems.forEach(link => {
            link.addEventListener('click', function() {
                this.classList.add('clicked');
                setTimeout(() => {
                    this.classList.remove('clicked');
                }, 300);
            });
        });
    </script>
    <!-- 인스타그램 퍼가기(embed)가 보이게 하는 스크립트 -->
    <script async src="//www.instagram.com/embed.js"></script>
</body>
</html>
