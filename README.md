<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Al Nassr FC - The Global Club | النصر السعودي</title>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800;900&family=Montserrat:wght@400;600;700;800;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        :root {
            --primary: #F4C430;
            --primary-dark: #D4A017;
            --secondary: #003366;
            --secondary-light: #004080;
            --accent: #FFD700;
            --dark: #0a0a0a;
            --dark-light: #1a1a2e;
            --light: #ffffff;
            --gray: #2d2d3a;
            --text-gray: #a0a0a0;
            --card-bg: rgba(26, 26, 46, 0.8);
            --glass: rgba(255, 255, 255, 0.05);
            --shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
        }

        [data-theme="light"] {
            --dark: #f5f5f5;
            --dark-light: #ffffff;
            --light: #1a1a2e;
            --gray: #e0e0e0;
            --text-gray: #666;
            --card-bg: rgba(255, 255, 255, 0.9);
            --glass: rgba(0, 0, 0, 0.05);
            --shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Tajawal', 'Montserrat', sans-serif;
            background: var(--dark);
            color: var(--light);
            overflow-x: hidden;
            transition: background 0.3s, color 0.3s;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 12px;
        }
        ::-webkit-scrollbar-track {
            background: var(--dark);
        }
        ::-webkit-scrollbar-thumb {
            background: linear-gradient(var(--primary), var(--primary-dark));
            border-radius: 6px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: var(--accent);
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(20px);
            z-index: 1000;
            padding: 0.8rem 5%;
            border-bottom: 3px solid var(--primary);
            transition: all 0.3s;
        }

        [data-theme="light"] nav {
            background: rgba(255, 255, 255, 0.95);
            border-bottom-color: var(--secondary);
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 1.6rem;
            font-weight: 900;
            color: var(--primary);
            text-decoration: none;
        }

        .logo img {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            object-fit: cover;
            border: 2px solid var(--primary);
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
            align-items: center;
        }

        .nav-links a {
            color: var(--light);
            text-decoration: none;
            font-weight: 700;
            font-size: 0.95rem;
            transition: all 0.3s;
            position: relative;
            padding: 0.5rem 0;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: 0;
            right: 0;
            width: 0;
            height: 3px;
            background: var(--primary);
            transition: width 0.3s;
            border-radius: 2px;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-controls {
            display: flex;
            gap: 1rem;
            align-items: center;
        }

        .control-btn {
            background: var(--glass);
            border: 2px solid var(--primary);
            color: var(--primary);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.1rem;
            transition: all 0.3s;
        }

        .control-btn:hover {
            background: var(--primary);
            color: var(--secondary);
            transform: scale(1.1);
        }

        .lang-btn {
            font-family: 'Tajawal', sans-serif;
            font-weight: 700;
            font-size: 0.85rem;
            width: auto;
            padding: 0 15px;
            border-radius: 20px;
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--primary);
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            margin-top: 70px;
            min-height: 100vh;
            background: linear-gradient(135deg, rgba(0,51,102,0.85) 0%, rgba(10,10,10,0.9) 50%, rgba(244,196,48,0.1) 100%),
                        url('https://kimi-web-img.moonshot.cn/img/www.timeoutriyadh.com/fa6808511dcb9e8e51ca4a9cf8f720ea3668224b.jpg') center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23f4c430' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
            opacity: 0.5;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            animation: fadeInUp 1.2s ease;
            max-width: 900px;
            padding: 2rem;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: var(--secondary);
            padding: 0.6rem 2rem;
            border-radius: 50px;
            font-weight: 800;
            margin-bottom: 2rem;
            font-size: 1rem;
            box-shadow: 0 4px 20px rgba(244, 196, 48, 0.4);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .hero h1 {
            font-size: 4.5rem;
            font-weight: 900;
            margin-bottom: 1rem;
            line-height: 1.2;
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 50%, var(--primary) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: none;
        }

        .hero .subtitle {
            font-size: 1.4rem;
            margin-bottom: 1rem;
            color: var(--text-gray);
            font-weight: 500;
        }

        .hero-description {
            font-size: 1.1rem;
            margin-bottom: 3rem;
            color: var(--text-gray);
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            line-height: 1.8;
        }

        .hero-stats {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 1.5rem;
            margin-top: 3rem;
        }

        .stat-box {
            background: var(--card-bg);
            padding: 1.8rem 1rem;
            border-radius: 20px;
            border: 1px solid rgba(244, 196, 48, 0.2);
            backdrop-filter: blur(10px);
            transition: all 0.4s;
            position: relative;
            overflow: hidden;
        }

        .stat-box::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            transform: scaleX(0);
            transition: transform 0.3s;
        }

        .stat-box:hover::before {
            transform: scaleX(1);
        }

        .stat-box:hover {
            transform: translateY(-8px);
            border-color: var(--primary);
            box-shadow: 0 15px 40px rgba(244, 196, 48, 0.2);
        }

        .stat-icon {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 0.8rem;
        }

        .stat-box h3 {
            font-size: 2.8rem;
            color: var(--primary);
            font-weight: 900;
            line-height: 1;
        }

        .stat-box span {
            font-size: 0.85rem;
            color: var(--text-gray);
            margin-top: 0.5rem;
            display: block;
        }

        /* Sections General */
        section {
            padding: 6rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-label {
            display: inline-block;
            background: rgba(244, 196, 48, 0.1);
            color: var(--primary);
            padding: 0.4rem 1.2rem;
            border-radius: 50px;
            font-size: 0.85rem;
            font-weight: 700;
            margin-bottom: 1rem;
            border: 1px solid rgba(244, 196, 48, 0.3);
        }

        .section-header h2 {
            font-size: 2.8rem;
            color: var(--primary);
            margin-bottom: 1rem;
            position: relative;
            display: inline-block;
            font-weight: 900;
        }

        .section-header h2::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            border-radius: 2px;
        }

        .section-header p {
            color: var(--text-gray);
            margin-top: 1.5rem;
            font-size: 1.1rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        /* Standings Table */
        .table-container {
            background: var(--card-bg);
            border-radius: 24px;
            padding: 2.5rem;
            overflow-x: auto;
            border: 1px solid rgba(244, 196, 48, 0.1);
            box-shadow: var(--shadow);
        }

        .standings-table {
            width: 100%;
            border-collapse: separate;
            border-spacing: 0 8px;
        }

        .standings-table th {
            background: var(--secondary);
            color: var(--primary);
            padding: 1.2rem 1rem;
            text-align: center;
            font-weight: 800;
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .standings-table th:first-child {
            border-radius: 0 12px 12px 0;
        }

        .standings-table th:last-child {
            border-radius: 12px 0 0 12px;
        }

        .standings-table td {
            padding: 1.2rem 1rem;
            text-align: center;
            background: var(--glass);
            font-weight: 600;
            transition: all 0.3s;
        }

        .standings-table tr:hover td {
            background: rgba(244, 196, 48, 0.08);
            transform: scale(1.01);
        }

        .team-cell {
            display: flex;
            align-items: center;
            gap: 12px;
            justify-content: flex-start;
            font-weight: 800;
        }

        .team-logo-small {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            object-fit: cover;
        }

        .rank-badge {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 32px;
            height: 32px;
            border-radius: 50%;
            font-weight: 900;
            font-size: 0.9rem;
        }

        .rank-1 { background: linear-gradient(135deg, var(--primary), var(--accent)); color: var(--secondary); }
        .rank-2 { background: #C0C0C0; color: #333; }
        .rank-3 { background: #CD7F32; color: #fff; }

        .highlight-nassr td {
            background: rgba(244, 196, 48, 0.15) !important;
            border-right: 4px solid var(--primary);
            font-weight: 900;
        }

        .highlight-nassr td:first-child {
            border-radius: 0 12px 12px 0;
        }

        .highlight-nassr td:last-child {
            border-radius: 12px 0 0 12px;
        }

        .pts-cell {
            font-size: 1.3rem;
            color: var(--primary);
            font-weight: 900;
        }

        /* Players Section */
        .players-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 2.5rem;
        }

        .player-card {
            background: var(--card-bg);
            border-radius: 24px;
            overflow: hidden;
            border: 1px solid rgba(244, 196, 48, 0.1);
            transition: all 0.4s;
            position: relative;
            box-shadow: var(--shadow);
        }

        .player-card:hover {
            transform: translateY(-12px);
            box-shadow: 0 25px 50px rgba(244, 196, 48, 0.25);
            border-color: var(--primary);
        }

        .player-image-container {
            height: 380px;
            position: relative;
            overflow: hidden;
            background: linear-gradient(135deg, var(--secondary) 0%, var(--dark) 100%);
        }

        .player-image-container::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(to top, var(--dark) 0%, transparent 50%);
            z-index: 2;
        }

        .player-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: top;
            transition: transform 0.5s;
        }

        .player-card:hover .player-img {
            transform: scale(1.1);
        }

        .player-number {
            position: absolute;
            top: 20px;
            right: 20px;
            font-size: 4rem;
            font-weight: 900;
            color: rgba(244, 196, 48, 0.3);
            z-index: 3;
            line-height: 1;
        }

        .player-flag {
            position: absolute;
            top: 20px;
            left: 20px;
            width: 40px;
            height: 30px;
            border-radius: 4px;
            object-fit: cover;
            z-index: 3;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }

        .player-info {
            padding: 2rem;
            position: relative;
            z-index: 3;
            margin-top: -60px;
        }

        .player-name {
            font-size: 1.4rem;
            color: var(--primary);
            margin-bottom: 0.3rem;
            font-weight: 900;
        }

        .player-position {
            color: var(--text-gray);
            font-size: 0.9rem;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .player-position i {
            color: var(--primary);
        }

        .player-bio {
            font-size: 0.9rem;
            color: var(--text-gray);
            margin-bottom: 1.5rem;
            line-height: 1.6;
        }

        .player-stats-row {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 0.8rem;
        }

        .player-stat-box {
            background: var(--glass);
            padding: 1rem;
            border-radius: 12px;
            text-align: center;
            border: 1px solid rgba(244, 196, 48, 0.1);
            transition: all 0.3s;
        }

        .player-stat-box:hover {
            background: rgba(244, 196, 48, 0.1);
            transform: translateY(-3px);
        }

        .player-stat-box span {
            display: block;
            font-size: 1.4rem;
            font-weight: 900;
            color: var(--primary);
        }

        .player-stat-box small {
            color: var(--text-gray);
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* Coach Section */
        .coach-section {
            background: linear-gradient(135deg, rgba(0,51,102,0.3) 0%, rgba(10,10,10,0.5) 100%);
            border-radius: 24px;
            padding: 3rem;
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 3rem;
            align-items: center;
            border: 1px solid rgba(244, 196, 48, 0.2);
            box-shadow: var(--shadow);
        }

        .coach-image {
            width: 100%;
            height: 350px;
            object-fit: cover;
            border-radius: 20px;
            border: 3px solid var(--primary);
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .coach-info h3 {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .coach-role {
            color: var(--text-gray);
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
        }

        .coach-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1.5rem;
            margin-top: 2rem;
        }

        .coach-stat {
            background: var(--glass);
            padding: 1.5rem;
            border-radius: 16px;
            text-align: center;
            border: 1px solid rgba(244, 196, 48, 0.1);
        }

        .coach-stat h4 {
            font-size: 2rem;
            color: var(--primary);
            font-weight: 900;
        }

        .coach-stat span {
            color: var(--text-gray);
            font-size: 0.85rem;
        }

        /* Matches Section */
        .matches-container {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .match-card {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 2rem;
            display: grid;
            grid-template-columns: 1fr auto 1fr auto;
            gap: 2rem;
            align-items: center;
            border: 1px solid rgba(244, 196, 48, 0.1);
            transition: all 0.4s;
            box-shadow: var(--shadow);
        }

        .match-card:hover {
            border-color: var(--primary);
            transform: translateX(-8px);
            box-shadow: 0 15px 40px rgba(244, 196, 48, 0.15);
        }

        .match-team {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.8rem;
        }

        .match-team.home {
            align-items: flex-end;
        }

        .match-team.away {
            align-items: flex-start;
        }

        .match-team img {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            object-fit: cover;
            border: 2px solid var(--primary);
        }

        .match-team-name {
            font-weight: 800;
            font-size: 1.2rem;
        }

        .match-vs {
            font-size: 1.8rem;
            font-weight: 900;
            color: var(--primary);
            background: rgba(244, 196, 48, 0.1);
            width: 60px;
            height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            border: 2px solid var(--primary);
        }

        .match-details {
            text-align: center;
            color: var(--text-gray);
        }

        .match-details .date {
            font-size: 1rem;
            font-weight: 700;
            color: var(--light);
            margin-bottom: 0.3rem;
        }

        .match-details .time {
            font-size: 0.9rem;
            margin-bottom: 0.3rem;
        }

        .match-details .venue {
            font-size: 0.85rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }

        .match-details .venue i {
            color: var(--primary);
        }

        .match-status {
            background: var(--primary);
            color: var(--secondary);
            padding: 0.6rem 1.5rem;
            border-radius: 12px;
            font-weight: 800;
            font-size: 0.9rem;
            white-space: nowrap;
        }

        .match-status.played {
            background: #28a745;
            color: white;
        }

        /* Trophies Section */
        .trophies-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 2rem;
        }

        .trophy-card {
            background: var(--card-bg);
            border-radius: 24px;
            padding: 2.5rem 2rem;
            text-align: center;
            border: 1px solid rgba(244, 196, 48, 0.1);
            transition: all 0.4s;
            position: relative;
            overflow: hidden;
            box-shadow: var(--shadow);
        }

        .trophy-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            transform: scaleX(0);
            transition: transform 0.4s;
        }

        .trophy-card:hover::before {
            transform: scaleX(1);
        }

        .trophy-card:hover {
            transform: translateY(-8px);
            border-color: var(--primary);
            box-shadow: 0 20px 40px rgba(244, 196, 48, 0.2);
        }

        .trophy-icon {
            font-size: 3.5rem;
            color: var(--primary);
            margin-bottom: 1.5rem;
            transition: transform 0.3s;
        }

        .trophy-card:hover .trophy-icon {
            transform: scale(1.2) rotate(10deg);
        }

        .trophy-count {
            font-size: 3rem;
            font-weight: 900;
            color: var(--primary);
            display: block;
            line-height: 1;
            margin-bottom: 0.5rem;
        }

        .trophy-name {
            color: var(--text-gray);
            font-size: 1rem;
            font-weight: 600;
        }

        .trophy-years {
            font-size: 0.8rem;
            color: var(--text-gray);
            margin-top: 0.5rem;
            opacity: 0.7;
        }

        /* Stadium Section */
        .stadium-section {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        }

        .stadium-image {
            border-radius: 24px;
            overflow: hidden;
            box-shadow: var(--shadow);
            border: 3px solid var(--primary);
        }

        .stadium-image img {
            width: 100%;
            height: 400px;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .stadium-image:hover img {
            transform: scale(1.05);
        }

        .stadium-info h3 {
            font-size: 2.2rem;
            color: var(--primary);
            margin-bottom: 1rem;
        }

        .stadium-details {
            display: grid;
            gap: 1.2rem;
            margin-top: 2rem;
        }

        .stadium-detail {
            display: flex;
            align-items: center;
            gap: 1rem;
            background: var(--glass);
            padding: 1.2rem;
            border-radius: 12px;
            border: 1px solid rgba(244, 196, 48, 0.1);
        }

        .stadium-detail i {
            font-size: 1.5rem;
            color: var(--primary);
            width: 40px;
            text-align: center;
        }

        .stadium-detail div {
            flex: 1;
        }

        .stadium-detail strong {
            display: block;
            color: var(--light);
            font-size: 1.1rem;
        }

        .stadium-detail span {
            color: var(--text-gray);
            font-size: 0.9rem;
        }

        /* History Timeline */
        .timeline {
            position: relative;
            padding: 2rem 0;
        }

        .timeline::before {
            content: '';
            position: absolute;
            right: 50%;
            top: 0;
            bottom: 0;
            width: 4px;
            background: linear-gradient(to bottom, var(--primary), var(--secondary), var(--primary));
            transform: translateX(50%);
            border-radius: 2px;
        }

        .timeline-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 4rem;
            position: relative;
        }

        .timeline-item:nth-child(even) {
            flex-direction: row-reverse;
        }

        .timeline-content {
            width: 42%;
            background: var(--card-bg);
            padding: 2.5rem;
            border-radius: 20px;
            border: 1px solid rgba(244, 196, 48, 0.2);
            position: relative;
            box-shadow: var(--shadow);
            transition: all 0.3s;
        }

        .timeline-content:hover {
            transform: scale(1.02);
            border-color: var(--primary);
        }

        .timeline-year {
            position: absolute;
            right: 50%;
            transform: translateX(50%);
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: var(--secondary);
            padding: 0.8rem 2rem;
            border-radius: 50px;
            font-weight: 900;
            font-size: 1.2rem;
            z-index: 2;
            box-shadow: 0 0 30px rgba(244, 196, 48, 0.5);
            border: 3px solid var(--dark);
        }

        .timeline-content h3 {
            color: var(--primary);
            margin-bottom: 0.8rem;
            font-size: 1.4rem;
            font-weight: 800;
        }

        .timeline-content p {
            color: var(--text-gray);
            line-height: 1.7;
            font-size: 0.95rem;
        }

        /* Footer */
        footer {
            background: var(--dark-light);
            padding: 4rem 5% 2rem;
            text-align: center;
            border-top: 3px solid var(--primary);
            margin-top: 4rem;
        }

        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
        }

        .footer-logo {
            font-size: 2rem;
            font-weight: 900;
            color: var(--primary);
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
        }

        .footer-logo img {
            width: 60px;
            height: 60px;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin: 2rem 0;
        }

        .social-links a {
            color: var(--light);
            font-size: 1.8rem;
            transition: all 0.3s;
            width: 50px;
            height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            background: var(--glass);
            border: 2px solid transparent;
        }

        .social-links a:hover {
            color: var(--primary);
            border-color: var(--primary);
            transform: translateY(-5px);
            background: rgba(244, 196, 48, 0.1);
        }

        .footer-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin: 2rem 0;
            flex-wrap: wrap;
        }

        .footer-links a {
            color: var(--text-gray);
            text-decoration: none;
            font-weight: 600;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: var(--primary);
        }

        footer p {
            color: var(--text-gray);
            margin-top: 2rem;
            font-size: 0.9rem;
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }

        .animate-on-scroll {
            opacity: 0;
            transform: translateY(40px);
            transition: all 0.8s ease;
        }

        .animate-on-scroll.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Particles */
        .particle {
            position: absolute;
            width: 6px;
            height: 6px;
            background: var(--primary);
            border-radius: 50%;
            pointer-events: none;
            opacity: 0.6;
            animation: float-up 15s linear infinite;
        }

        @keyframes float-up {
            to {
                transform: translateY(-100vh) rotate(720deg);
                opacity: 0;
            }
        }

        /* Responsive */
        @media (max-width: 1024px) {
            .hero h1 { font-size: 3rem; }
            .hero-stats { grid-template-columns: repeat(2, 1fr); }
            .coach-section { grid-template-columns: 1fr; text-align: center; }
            .coach-image { max-width: 300px; margin: 0 auto; }
            .stadium-section { grid-template-columns: 1fr; }
            .match-card { grid-template-columns: 1fr; text-align: center; gap: 1rem; }
            .match-team.home, .match-team.away { align-items: center; }
        }

        @media (max-width: 768px) {
            .nav-links { 
                display: none; 
                position: absolute;
                top: 100%;
                left: 0;
                right: 0;
                background: var(--dark);
                flex-direction: column;
                padding: 2rem;
                gap: 1.5rem;
                border-bottom: 3px solid var(--primary);
            }
            .nav-links.active { display: flex; }
            .mobile-menu-btn { display: block; }
            .hero { margin-top: 60px; min-height: auto; padding: 4rem 1rem; }
            .hero h1 { font-size: 2.2rem; }
            .hero-stats { grid-template-columns: repeat(2, 1fr); gap: 1rem; }
            .stat-box h3 { font-size: 2rem; }
            section { padding: 3rem 1rem; }
            .section-header h2 { font-size: 2rem; }
            .timeline::before { right: 20px; }
            .timeline-item, .timeline-item:nth-child(even) { flex-direction: column; align-items: flex-end; }
            .timeline-content { width: calc(100% - 50px); margin-right: 40px; }
            .timeline-year { right: 20px; transform: none; }
            .players-grid { grid-template-columns: 1fr; }
            .trophies-grid { grid-template-columns: repeat(2, 1fr); }
            .coach-stats { grid-template-columns: 1fr; }
        }

        /* Loading Animation */
        .loading-screen {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: var(--dark);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 9999;
            transition: opacity 0.5s, visibility 0.5s;
        }

        .loading-screen.hidden {
            opacity: 0;
            visibility: hidden;
        }

        .loader {
            width: 80px;
            height: 80px;
            border: 4px solid rgba(244, 196, 48, 0.1);
            border-top-color: var(--primary);
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin-bottom: 2rem;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        .loading-text {
            color: var(--primary);
            font-size: 1.2rem;
            font-weight: 700;
            animation: pulse 1.5s infinite;
        }
    </style>
</head>
<body>

    <!-- Loading Screen -->
    <div class="loading-screen" id="loadingScreen">
        <div class="loader"></div>
        <div class="loading-text" data-en="Loading Al Nassr Experience..." data-ar="جاري تحميل تجربة النصر...">جاري تحميل تجربة النصر...</div>
    </div>

    <!-- Navigation -->
    <nav id="navbar">
        <div class="nav-container">
            <a href="#home" class="logo">
                <img src="https://kimi-web-img.moonshot.cn/img/upload.wikimedia.org/9b59d4be5331d550397d13f631091895fc4fc8ea.png" alt="Al Nassr Logo">
                <span data-en="Al Nassr FC" data-ar="النصر السعودي">النصر السعودي</span>
            </a>
            
            <ul class="nav-links" id="navLinks">
                <li><a href="#home" data-en="Home" data-ar="الرئيسية">الرئيسية</a></li>
                <li><a href="#standings" data-en="Standings" data-ar="الترتيب">الترتيب</a></li>
                <li><a href="#players" data-en="Players" data-ar="اللاعبين">اللاعبين</a></li>
                <li><a href="#coach" data-en="Coach" data-ar="المدرب">المدرب</a></li>
                <li><a href="#matches" data-en="Matches" data-ar="المباريات">المباريات</a></li>
                <li><a href="#stadium" data-en="Stadium" data-ar="الملعب">الملعب</a></li>
                <li><a href="#trophies" data-en="Trophies" data-ar="البطولات">البطولات</a></li>
                <li><a href="#history" data-en="History" data-ar="التاريخ">التاريخ</a></li>
            </ul>

            <div class="nav-controls">
                <button class="control-btn lang-btn" id="langBtn" onclick="toggleLanguage()">EN</button>
                <button class="control-btn" id="themeBtn" onclick="toggleTheme()">
                    <i class="fas fa-moon"></i>
                </button>
                <button class="control-btn" id="soundBtn" onclick="toggleSound()">
                    <i class="fas fa-volume-up"></i>
                </button>
                <button class="mobile-menu-btn" onclick="toggleMobileMenu()">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <div class="hero-badge">
                <i class="fas fa-crown"></i>
                <span data-en="Season 2025-2026" data-ar="الموسم 2025-2026">الموسم 2025-2026</span>
            </div>
            <h1 data-en="Al Nassr Saudi Club" data-ar="نادي النصر السعودي">نادي النصر السعودي</h1>
            <p class="subtitle" data-en="The Global Club Leading the League" data-ar="العالمي يتصدر الدوري">العالمي يتصدر الدوري</p>
            <p class="hero-description" data-en="Led by legendary Cristiano Ronaldo, Al Nassr dominates the Saudi Pro League with 76 points from 29 matches, 8 points ahead of Al Hilal." data-ar="بقيادة الأسطورة كريستيانو رونالدو، يتصدر النصر دوري روشن السعودي بـ 76 نقطة من 29 مباراة، بفارق 8 نقاط عن الهلال.">
                بقيادة الأسطورة كريستيانو رونالدو، يتصدر النصر دوري روشن السعودي بـ 76 نقطة من 29 مباراة، بفارق 8 نقاط عن الهلال.
            </p>
            
            <div class="hero-stats">
                <div class="stat-box animate-on-scroll">
                    <div class="stat-icon"><i class="fas fa-trophy"></i></div>
                    <h3 class="counter" data-target="9">0</h3>
                    <span data-en="League Titles" data-ar="بطولات الدوري">بطولات الدوري</span>
                </div>
                <div class="stat-box animate-on-scroll">
                    <div class="stat-icon"><i class="fas fa-star"></i></div>
                    <h3 class="counter" data-target="76">0</h3>
                    <span data-en="Points This Season" data-ar="نقطة هذا الموسم">نقطة هذا الموسم</span>
                </div>
                <div class="stat-box animate-on-scroll">
                    <div class="stat-icon"><i class="fas fa-futbol"></i></div>
                    <h3 class="counter" data-target="25">0</h3>
                    <span data-en="Wins This Season" data-ar="فوز هذا الموسم">فوز هذا الموسم</span>
                </div>
                <div class="stat-box animate-on-scroll">
                    <div class="stat-icon"><i class="fas fa-fire"></i></div>
                    <h3 class="counter" data-target="79">0</h3>
                    <span data-en="Goals Scored" data-ar="هدف مسجل">هدف مسجل</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Standings Section -->
    <section id="standings">
        <div class="section-header animate-on-scroll">
            <span class="section-label" data-en="Saudi Pro League" data-ar="دوري روشن السعودي">دوري روشن السعودي</span>
            <h2 data-en="League Standings" data-ar="ترتيب الدوري">ترتيب الدوري</h2>
            <p data-en="Al Nassr leads the table with a comfortable 8-point gap" data-ar="النصر يتصدر الجدول بفارق 8 نقاط مريح">النصر يتصدر الجدول بفارق 8 نقاط مريح</p>
        </div>
        
        <div class="table-container animate-on-scroll">
            <table class="standings-table">
                <thead>
                    <tr>
                        <th>#</th>
                        <th data-en="Team" data-ar="الفريق">الفريق</th>
                        <th data-en="P" data-ar="ل">ل</th>
                        <th data-en="W" data-ar="ف">ف</th>
                        <th data-en="D" data-ar="ت">ت</th>
                        <th data-en="L" data-ar="خ">خ</th>
                        <th data-en="GF" data-ar="له">له</th>
                        <th data-en="GA" data-ar="عليه">عليه</th>
                        <th data-en="GD" data-ar="الفارق">الفارق</th>
                        <th data-en="Pts" data-ar="نقاط">نقاط</th>
                    </tr>
                </thead>
                <tbody>
                    <tr class="highlight-nassr">
                        <td><span class="rank-badge rank-1">1</span></td>
                        <td class="team-cell">
                            <img src="https://kimi-web-img.moonshot.cn/img/upload.wikimedia.org/9b59d4be5331d550397d13f631091895fc4fc8ea.png" class="team-logo-small" alt="Al Nassr">
                            <span data-en="Al Nassr" data-ar="النصر">النصر</span>
                        </td>
                        <td>29</td>
                        <td>25</td>
                        <td>1</td>
                        <td>3</td>
                        <td>79</td>
                        <td>21</td>
                        <td style="color: #28a745; font-weight: 900;">+58</td>
                        <td class="pts-cell">76</td>
                    </tr>
                    <tr>
                        <td><span class="rank-badge rank-2">2</span></td>
                        <td class="team-cell">
                            <div style="width:30px;height:30px;background:#1e3a8a;border-radius:50%;display:flex;align-items:center;justify-content:center;color:white;font-weight:900;font-size:0.7rem;">هلال</div>
                            <span data-en="Al Hilal" data-ar="الهلال">الهلال</span>
                        </td>
                        <td>28</td>
                        <td>20</td>
                        <td>8</td>
                        <td>0</td>
                        <td>75</td>
                        <td>25</td>
                        <td style="color: #28a745;">+50</td>
                        <td class="pts-cell">68</td>
                    </tr>
                    <tr>
                        <td><span class="rank-badge rank-3">3</span></td>
                        <td class="team-cell">
                            <div style="width:30px;height:30px;background:#dc2626;border-radius:50%;display:flex;align-items:center;justify-content:center;color:white;font-weight:900;font-size:0.7rem;">أهلي</div>
                            <span data-en="Al Ahli" data-ar="الأهلي">الأهلي</span>
                        </td>
                        <td>28</td>
                        <td>20</td>
                        <td>6</td>
                        <td>2</td>
                        <td>55</td>
                        <td>20</td>
                        <td style="color: #28a745;">+35</td>
                        <td class="pts-cell">66</td>
                    </tr>
                    <tr>
                        <td><span class="rank-badge" style="background: var(--gray); color: var(--light);">4</span></td>
                        <td class="team-cell">
                            <div style="width:30px;height:30px;background:#fbbf24;border-radius:50%;display:flex;align-items:center;justify-content:center;color:#1a1a2e;font-weight:900;font-size:0.7rem;">قادسية</div>
                            <span data-en="Al Qadsiah" data-ar="القادسية">القادسية</span>
                        </td>
                        <td>29</td>
                        <td>18</td>
                        <td>8</td>
                        <td>3</td>
                        <td>67</td>
                        <td>31</td>
                        <td style="color: #28a745;">+36</td>
                        <td class="pts-cell">62</td>
                    </tr>
                    <tr>
                        <td><span class="rank-badge" style="background: var(--gray); color: var(--light);">5</span></td>
                        <td class="team-cell">
                            <div style="width:30px;height:30px;background:#7c3aed;border-radius:50%;display:flex;align-items:center;justify-content:center;color:white;font-weight:900;font-size:0.7rem;">تعاون</div>
                            <span data-en="Al Taawoun" data-ar="التعاون">التعاون</span>
                        </td>
                        <td>29</td>
                        <td>14</td>
                        <td>7</td>
                        <td>8</td>
                        <td>52</td>
                        <td>38</td>
                        <td style="color: #28a745;">+14</td>
                        <td class="pts-cell">49</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </section>

    <!-- Players Section -->
    <section id="players">
        <div class="section-header animate-on-scroll">
            <span class="section-label" data-en="Squad" data-ar="التشكيلة">التشكيلة</span>
            <h2 data-en="Star Players" data-ar="نجوم الفريق">نجوم الفريق</h2>
            <p data-en="Meet the world-class talents wearing the yellow jersey" data-ar="تعرف على المواهب العالمية التي ترتدي القميص الأصفر">تعرف على المواهب العالمية التي ترتدي القميص الأصفر</p>
        </div>

        <div class="players-grid">
            <!-- Ronaldo -->
            <div class="player-card animate-on-scroll">
                <div class="player-image-container">
                    <img src="https://kimi-web-img.moonshot.cn/img/assets.goal.com/486130535505c8a111439ebc2c95b31e87069bd4.jpg" class="player-img" alt="Cristiano Ronaldo">
                    <span class="player-number">7</span>
                    <img src="https://flagcdn.com/w80/pt.png" class="player-flag" alt="Portugal">
                </div>
                <div class="player-info">
                    <h3 class="player-name" data-en="Cristiano Ronaldo" data-ar="كريستيانو رونالدو">كريستيانو رونالدو</h3>
                    <div class="player-position">
                        <i class="fas fa-crosshairs"></i>
                        <span data-en="Forward - Portugal" data-ar="مهاجم - البرتغال">مهاجم - البرتغال</span>
                    </div>
                    <p class="player-bio" data-en="The legendary captain with over 900 career goals. Top scorer of the team and the league, aiming to win the title before his departure." data-ar="القائد الأسطوري بأكثر من 900 هدف في مسيرته. هداف الفريق والدوري، يسعى لتحقيق اللقب قبل رحيله.">
                        القائد الأسطوري بأكثر من 900 هدف في مسيرته. هداف الفريق والدوري، يسعى لتحقيق اللقب قبل رحيله.
                    </p>
                    <div class="player-stats-row">
                        <div class="player-stat-box">
                            <span>29</span>
                            <small data-en="Matches" data-ar="مباراة">مباراة</small>
                        </div>
                        <div class="player-stat-box">
                            <span>25+</span>
                            <small data-en="Goals" data-ar="أهداف">أهداف</small>
                        </div>
                        <div class="player-stat-box">
                            <span>7</span>
                            <small data-en="Assists" data-ar="صناعة">صناعة</small>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Mane -->
            <div class="player-card animate-on-scroll">
                <div class="player-image-container">
                    <img src="https://kimi-web-img.moonshot.cn/img/www.euro-soccer-cards.com/c971ac6a9428c21c292aa3c2057988252a129757.jpg" class="player-img" alt="Sadio Mane">
                    <span class="player-number">10</span>
                    <img src="https://flagcdn.com/w80/sn.png" class="player-flag" alt="Senegal">
                </div>
                <div class="player-info">
                    <h3 class="player-name" data-en="Sadio Mane" data-ar="ساديو ماني">ساديو ماني</h3>
                    <div class="player-position">
                        <i class="fas fa-bolt"></i>
                        <span data-en="Winger - Senegal" data-ar="جناح - السنغال">جناح - السنغال</span>
                    </div>
                    <p class="player-bio" data-en="One of the most dangerous attacking weapons. Contributed 75 goal involvements in 113 matches for Al Nassr." data-ar="أحد أخطر الأسلحة الهجومية. سجل 75 مساهمة هدفية في 113 مباراة مع النصر.">
                        أحد أخطر الأسلحة الهجومية. سجل 75 مساهمة هدفية في 113 مباراة مع النصر.
                    </p>
                    <div class="player-stats-row">
                        <div class="player-stat-box">
                            <span>29</span>
                            <small data-en="Matches" data-ar="مباراة">مباراة</small>
                        </div>
                        <div class="player-stat-box">
                            <span>15+</span>
                            <small data-en="Goals" data-ar="أهداف">أهداف</small>
                        </div>
                        <div class="player-stat-box">
                            <span>10</span>
                            <small data-en="Assists" data-ar="صناعة">صناعة</small>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Joao Felix -->
            <div class="player-card animate-on-scroll">
                <div class="player-image-container">
                    <img src="https://kimi-web-img.moonshot.cn/img/assets.the-afc.com/9d910a3abfcf0be5f2235390cba3643b592da881.jpg" class="player-img" alt="Joao Felix">
                    <span class="player-number">79</span>
                    <img src="https://flagcdn.com/w80/pt.png" class="player-flag" alt="Portugal">
                </div>
                <div class="player-info">
                    <h3 class="player-name" data-en="Joao Felix" data-ar="جواو فيليكس">جواو فيليكس</h3>
                    <div class="player-position">
                        <i class="fas fa-magic"></i>
                        <span data-en="Second Striker - Portugal" data-ar="مهاجم ثانٍ - البرتغال">مهاجم ثانٍ - البرتغال</span>
                    </div>
                    <p class="player-bio" data-en="30 goal involvements in 29 matches. One of the best signings of the season with incredible dribbling skills." data-ar="30 مساهمة هدفية في 29 مباراة. أحد أفضل صفقات الموسم بمهارات مراوغة لا تصدق.">
                        30 مساهمة هدفية في 29 مباراة. أحد أفضل صفقات الموسم بمهارات مراوغة لا تصدق.
                    </p>
                    <div class="player-stats-row">
                        <div class="player-stat-box">
                            <span>29</span>
                            <small data-en="Matches" data-ar="مباراة">مباراة</small>
                        </div>
                        <div class="player-stat-box">
                            <span>18</span>
                            <small data-en="Goals" data-ar="أهداف">أهداف</small>
                        </div>
                        <div class="player-stat-box">
                            <span>12</span>
                            <small data-en="Assists" data-ar="صناعة">صناعة</small>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Coman -->
            <div class="player-card animate-on-scroll">
                <div class="player-image-container">
                    <img src="https://kimi-web-img.moonshot.cn/img/resources.saudi-pro-league.pulselive.com/48f442e1383d2289102a840abc2b4002a5f383d3.jpeg" class="player-img" alt="Kingsley Coman">
                    <span class="player-number">11</span>
                    <img src="https://flagcdn.com/w80/fr.png" class="player-flag" alt="France">
                </div>
                <div class="player-info">
                    <h3 class="player-name" data-en="Kingsley Coman" data-ar="كينغسلي كومان">كينغسلي كومان</h3>
                    <div class="player-position">
                        <i class="fas fa-wind"></i>
                        <span data-en="Winger - France" data-ar="جناح - فرنسا">جناح - فرنسا</span>
                    </div>
                    <p class="player-bio" data-en="Fast and dangerous winger who joined from Bayern Munich. Adds significant attacking power to the team." data-ar="جناح سريع وخطير قادم من بايرن ميونخ. أضاف قوة هجومية كبيرة للفريق.">
                        جناح سريع وخطير قادم من بايرن ميونخ. أضاف قوة هجومية كبيرة للفريق.
                    </p>
                    <div class="player-stats-row">
                        <div class="player-stat-box">
                            <span>28</span>
                            <small data-en="Matches" data-ar="مباراة">مباراة</small>
                        </div>
                        <div class="player-stat-box">
                            <span>12</span>
                            <small data-en="Goals" data-ar="أهداف">أهداف</small>
                        </div>
                        <div class="player-stat-box">
                            <span>8</span>
                            <small data-en="Assists" data-ar="صناعة">صناعة</small>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Brozovic -->
            <div class="player-card animate-on-scroll">
                <div class="player-image-container">
                    <img src="https://kimi-web-img.moonshot.cn/img/static-files.saudi-pro-league.pulselive.com/65c535a880fbf55f0b679050ae680b1e852d4225.png" class="player-img" alt="Marcelo Brozovic">
                    <span class="player-number">77</span>
                    <img src="https://flagcdn.com/w80/hr.png" class="player-flag" alt="Croatia">
                </div>
                <div class="player-info">
                    <h3 class="player-name" data-en="Marcelo Brozovic" data-ar="مارسيلو بروزوفيتش">مارسيلو بروزوفيتش</h3>
                    <div class="player-position">
                        <i class="fas fa-shield-alt"></i>
                        <span data-en="Defensive Mid - Croatia" data-ar="وسط دفاعي - كرواتيا">وسط دفاعي - كرواتيا</span>
                    </div>
                    <p class="player-bio" data-en="The heart of midfield. Provides consistent performances and organizes play with excellence." data-ar="قلب الوسط. يقدم مستويات ثابتة ويُنظم اللعب ببراعة.">
                        قلب الوسط. يقدم مستويات ثابتة ويُنظم اللعب ببراعة.
                    </p>
                    <div class="player-stats-row">
                        <div class="player-stat-box">
                            <span>27</span>
                            <small data-en="Matches" data-ar="مباراة">مباراة</small>
                        </div>
                        <div class="player-stat-box">
                            <span>3</span>
                            <small data-en="Goals" data-ar="أهداف">أهداف</small>
                        </div>
                        <div class="player-stat-box">
                            <span>7</span>
                            <small data-en="Assists" data-ar="صناعة">صناعة</small>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Martinez -->
            <div class="player-card animate-on-scroll">
                <div class="player-image-container">
                    <img src="https://kimi-web-img.moonshot.cn/img/static-files.saudi-pro-league.pulselive.com/fd393da771de8ea9e0abb097f0e19efa7301caa2.png" class="player-img" alt="Inigo Martinez">
                    <span class="player-number">5</span>
                    <img src="https://flagcdn.com/w80/es.png" class="player-flag" alt="Spain">
                </div>
                <div class="player-info">
                    <h3 class="player-name" data-en="Inigo Martinez" data-ar="إنيغو مارتينيز">إنيغو مارتينيز</h3>
                    <div class="player-position">
                        <i class="fas fa-lock"></i>
                        <span data-en="Defender - Spain" data-ar="مدافع - إسبانيا">مدافع - إسبانيا</span>
                    </div>
                    <p class="player-bio" data-en="Defender coming from Barcelona. Provides outstanding performance in the backline." data-ar="مدافع قادم من برشلونة. يُقدم أداءً متميزاً في الخط الخلفي.">
                        مدافع قادم من برشلونة. يُقدم أداءً متميزاً في الخط الخلفي.
                    </p>
                    <div class="player-stats-row">
                        <div class="player-stat-box">
                            <span>26</span>
                            <small data-en="Matches" data-ar="مباراة">مباراة</small>
                        </div>
                        <div class="player-stat-box">
                            <span>4</span>
                            <small data-en="Goals" data-ar="أهداف">أهداف</small>
                        </div>
                        <div class="player-stat-box">
                            <span>2</span>
                            <small data-en="Assists" data-ar="صناعة">صناعة</small>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Coach Section -->
    <section id="coach">
        <div class="section-header animate-on-scroll">
            <span class="section-label" data-en="Technical Staff" data-ar="الجهاز الفني">الجهاز الفني</span>
            <h2 data-en="Head Coach" data-ar="المدرب">المدرب</h2>
            <p data-en="The Portuguese mastermind leading the team to glory" data-ar="العقلية البرتغالية التي تقود الفريق إلى المجد">العقلية البرتغالية التي تقود الفريق إلى المجد</p>
        </div>

        <div class="coach-section animate-on-scroll">
            <img src="https://kimi-web-img.moonshot.cn/img/resources.saudi-pro-league.pulselive.com/cfe2338efada47e9052a852c15470ba26a9b5808.jpg" class="coach-image" alt="Jorge Jesus">
            <div class="coach-info">
                <h3 data-en="Jorge Jesus" data-ar="جورجي جيسوس">جورجي جيسوس</h3>
                <p class="coach-role" data-en="Head Coach - Portugal" data-ar="المدير الفني - البرتغال">المدير الفني - البرتغال</p>
                <p data-en="Returned to the Saudi Pro League in July 2025. Known for his attacking philosophy and tactical intelligence. Previously coached Benfica, Sporting CP, and Al Hilal." data-ar="عاد إلى دوري روشن السعودي في يوليو 2025. معروف بفلسفته الهجومية وذكائه التكتيكي. درب سابقاً بنفيكا، سبورتينغ لشبونة، والهلال.">
                    عاد إلى دوري روشن السعودي في يوليو 2025. معروف بفلسفته الهجومية وذكائه التكتيكي. درب سابقاً بنفيكا، سبورتينغ لشبونة، والهلال.
                </p>
                <div class="coach-stats">
                    <div class="coach-stat">
                        <h4>72%</h4>
                        <span data-en="Win Rate" data-ar="نسبة الفوز">نسبة الفوز</span>
                    </div>
                    <div class="coach-stat">
                        <h4>29</h4>
                        <span data-en="Matches" data-ar="مباراة">مباراة</span>
                    </div>
                    <div class="coach-stat">
                        <h4>25</h4>
                        <span data-en="Wins" data-ar="فوز">فوز</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Matches Section -->
    <section id="matches">
        <div class="section-header animate-on-scroll">
            <span class="section-label" data-en="Fixtures" data-ar="المباريات">المباريات</span>
            <h2 data-en="Upcoming Matches" data-ar="المباريات القادمة">المباريات القادمة</h2>
            <p data-en="5 remaining matches to secure the league title" data-ar="5 مباريات متبقية لحسم لقب الدوري">5 مباريات متبقية لحسم لقب الدوري</p>
        </div>

        <div class="matches-container">
            <div class="match-card animate-on-scroll">
                <div class="match-team home">
                    <img src="https://kimi-web-img.moonshot.cn/img/upload.wikimedia.org/9b59d4be5331d550397d13f631091895fc4fc8ea.png" alt="Al Nassr">
                    <span class="match-team-name" data-en="Al Nassr" data-ar="النصر">النصر</span>
                </div>
                <div class="match-vs">VS</div>
                <div class="match-team away">
                    <div style="width:60px;height:60px;background:#dc2626;border-radius:50%;display:flex;align-items:center;justify-content:center;color:white;font-weight:900;">أهلي</div>
                    <span class="match-team-name" data-en="Al Ahli" data-ar="الأهلي">الأهلي</span>
                </div>
                <div class="match-details">
                    <div class="date" data-en="Tue, Apr 28" data-ar="الثلاثاء 28 أبريل">الثلاثاء 28 أبريل</div>
                    <div class="time">21:00</div>
                    <div class="venue"><i class="fas fa-map-marker-alt"></i> <span data-en="Al Awwal Park" data-ar="الأول بارك">الأول بارك</span></div>
                </div>
                <div class="match-status" data-en="Upcoming" data-ar="قادمة">قادمة</div>
            </div>

            <div class="match-card animate-on-scroll">
                <div class="match-team home">
                    <div style="width:60px;height:60px;background:#fbbf24;border-radius:50%;display:flex;align-items:center;justify-content:center;color:#1a1a2e;font-weight:900;">قادسية</div>
                    <span class="match-team-name" data-en="Al Qadsiah" data-ar="القادسية">القادسية</span>
                </div>
                <div class="match-vs">VS</div>
                <div class="match-team away">
                    <img src="https://kimi-web-img.moonshot.cn/img/upload.wikimedia.org/9b59d4be5331d550397d13f631091895fc4fc8ea.png" alt="Al Nassr">
                    <span class="match-team-name" data-en="Al Nassr" data-ar="النصر">النصر</span>
                </div>
                <div class="match-details">
                    <div class="date" data-en="Sat, May 2" data-ar="السبت 2 مايو">السبت 2 مايو</div>
                    <div class="time">21:00</div>
                    <div class="venue"><i class="fas fa-map-marker-alt"></i> <span data-en="Prince Mohammed bin Fahd Stadium" data-ar="استاد الأمير محمد بن فهد">استاد الأمير محمد بن فهد</span></div>
                </div>
                <div class="match-status" data-en="Upcoming" data-ar="قادمة">قادمة</div>
            </div>

            <div class="match-card animate-on-scroll">
                <div class="match-team home">
                    <img src="https://kimi-web-img.moonshot.cn/img/upload.wikimedia.org/9b59d4be5331d550397d13f631091895fc4fc8ea.png" alt="Al Nassr">
                    <span class="match-team-name" data-en="Al Nassr" data-ar="النصر">النصر</span>
                </div>
                <div class="match-vs">VS</div>
                <div class="match-team away">
                    <div style="width:60px;height:60px;background:#1e3a8a;border-radius:50%;display:flex;align-items:center;justify-content:center;color:white;font-weight:900;">هلال</div>
                    <span class="match-team-name" data-en="Al Hilal" data-ar="الهلال">الهلال</span>
                </div>
                <div class="match-details">
                    <div class="date" data-en="Thu, May 7" data-ar="الخميس 7 مايو">الخميس 7 مايو</div>
                    <div class="time">21:00</div>
                    <div class="venue"><i class="fas fa-map-marker-alt"></i> <span data-en="Al Awwal Park" data-ar="الأول بارك">الأول بارك</span></div>
                </div>
                <div class="match-status" data-en="Upcoming" data-ar="قادمة">قادمة</div>
            </div>

            <div class="match-card animate-on-scroll">
                <div class="match-team home">
                    <div style="width:60px;height:60px;background:#059669;border-radius:50%;display:flex;align-items:center;justify-content:center;color:white;font-weight:900;">شباب</div>
                    <span class="match-team-name" data-en="Al Shabab" data-ar="الشباب">الشباب</span>
                </div>
                <div class="match-vs">VS</div>
                <div class="match-team away">
                    <img src="https://kimi-web-img.moonshot.cn/img/upload.wikimedia.org/9b59d4be5331d550397d13f631091895fc4fc8ea.png" alt="Al Nassr">
                    <span class="match-team-name" data-en="Al Nassr" data-ar="النصر">النصر</span>
                </div>
                <div class="match-details">
                    <div class="date" data-en="Wed, May 13" data-ar="الأربعاء 13 مايو">الأربعاء 13 مايو</div>
                    <div class="time">21:00</div>
                    <div class="venue"><i class="fas fa-map-marker-alt"></i> <span data-en="Al Shabab Stadium" data-ar="استاد نادي الشباب">استاد نادي الشباب</span></div>
                </div>
                <div class="match-status" data-en="Upcoming" data-ar="قادمة">قادمة</div>
            </div>

            <div class="match-card animate-on-scroll">
                <div class="match-team home">
                    <img src="https://kimi-web-img.moonshot.cn/img/upload.wikimedia.org/9b59d4be5331d550397d13f631091895fc4fc8ea.png" alt="Al Nassr">
                    <span class="match-team-name" data-en="Al Nassr" data-ar="النصر">النصر</span>
                </div>
                <div class="match-vs">VS</div>
                <div class="match-team away">
                    <div style="width:60px;height:60px;background:#7c3aed;border-radius:50%;display:flex;align-items:center;justify-content:center;color:white;font-weight:900;">ضمك</div>
                    <span class="match-team-name" data-en="Damac" data-ar="ضمك">ضمك</span>
                </div>
                <div class="match-details">
                    <div class="date" data-en="Thu, May 21" data-ar="الخميس 21 مايو">الخميس 21 مايو</div>
                    <div class="time">21:00</div>
                    <div class="venue"><i class="fas fa-map-marker-alt"></i> <span data-en="Al Awwal Park" data-ar="الأول بارك">الأول بارك</span></div>
                </div>
                <div class="match-status" data-en="Upcoming" data-ar="قادمة">قادمة</div>
            </div>
        </div>
    </section>

    <!-- Stadium Section -->
    <section id="stadium">
        <div class="section-header animate-on-scroll">
            <span class="section-label" data-en="Home Ground" data-ar="الملعب">الملعب</span>
            <h2 data-en="Al Awwal Park" data-ar="الأول بارك">الأول بارك</h2>
            <p data-en="The fortress where legends are made" data-ar="الحصن الذي تُصنع فيه الأساطير">الحصن الذي تُصنع فيه الأساطير</p>
        </div>

        <div class="stadium-section animate-on-scroll">
            <div class="stadium-image">
                <img src="https://kimi-web-img.moonshot.cn/img/data2.nssmag.com/dac982671702dcad83f304c00baf3472af1790f9.webp" alt="Al Awwal Park Stadium">
            </div>
            <div class="stadium-info">
                <h3 data-en="Al Awwal Park" data-ar="ملعب الأول بارك">ملعب الأول بارك</h3>
                <p data-en="Located in the heart of Riyadh, Al Awwal Park is the home stadium of Al Nassr FC. With its modern facilities and passionate atmosphere, it has become one of the most iconic venues in Saudi football." data-ar="يقع في قلب الرياض، ملعب الأول بارك هو الملعب الرئيسي لنادي النصر. بمرافقه الحديثة وأجوائه المشحونة، أصبح من أبرز الملاعب في الكرة السعودية.">
                    يقع في قلب الرياض، ملعب الأول بارك هو الملعب الرئيسي لنادي النصر. بمرافقه الحديثة وأجوائه المشحونة، أصبح من أبرز الملاعب في الكرة السعودية.
                </p>
                <div class="stadium-details">
                    <div class="stadium-detail">
                        <i class="fas fa-users"></i>
                        <div>
                            <strong data-en="25,000" data-ar="25,000">25,000</strong>
                            <span data-en="Seating Capacity" data-ar="سعة الملعب">سعة الملعب</span>
                        </div>
                    </div>
                    <div class="stadium-detail">
                        <i class="fas fa-map-marker-alt"></i>
                        <div>
                            <strong data-en="Riyadh, Saudi Arabia" data-ar="الرياض، السعودية">الرياض، السعودية</strong>
                            <span data-en="Location" data-ar="الموقع">الموقع</span>
                        </div>
                    </div>
                    <div class="stadium-detail">
                        <i class="fas fa-calendar"></i>
                        <div>
                            <strong data-en="1986" data-ar="1986">1986</strong>
                            <span data-en="Year Opened" data-ar="سنة الافتتاح">سنة الافتتاح</span>
                        </div>
                    </div>
                    <div class="stadium-detail">
                        <i class="fas fa-star"></i>
                        <div>
                            <strong data-en="FIFA Standard" data-ar="معايير الفيفا">معايير الفيفا</strong>
                            <span data-en="Stadium Rating" data-ar="تصنيف الملعب">تصنيف الملعب</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Trophies Section -->
    <section id="trophies">
        <div class="section-header animate-on-scroll">
            <span class="section-label" data-en="Honors" data-ar="الإنجازات">الإنجازات</span>
            <h2 data-en="Club Trophies" data-ar="بطولات النادي">بطولات النادي</h2>
            <p data-en="A rich history of 23 official trophies" data-ar="تاريخ حافل بـ 23 بطولة رسمية">تاريخ حافل بـ 23 بطولة رسمية</p>
        </div>

        <div class="trophies-grid">
            <div class="trophy-card animate-on-scroll">
                <div class="trophy-icon"><i class="fas fa-trophy"></i></div>
                <span class="trophy-count">9</span>
                <div class="trophy-name" data-en="Saudi Pro League" data-ar="دوري المحترفين">دوري المحترفين</div>
                <div class="trophy-years">1974, 1980, 1981, 1989, 1994, 1995, 2014, 2015, 2019</div>
            </div>
            <div class="trophy-card animate-on-scroll">
                <div class="trophy-icon"><i class="fas fa-shield-alt"></i></div>
                <span class="trophy-count">6</span>
                <div class="trophy-name" data-en="King's Cup" data-ar="كأس الملك">كأس الملك</div>
                <div class="trophy-years">1974, 1976, 1981, 1986, 1987, 1990</div>
            </div>
            <div class="trophy-card animate-on-scroll">
                <div class="trophy-icon"><i class="fas fa-star"></i></div>
                <span class="trophy-count">3</span>
                <div class="trophy-name" data-en="Crown Prince Cup" data-ar="كأس ولي العهد">كأس ولي العهد</div>
                <div class="trophy-years">1973, 1974, 2014</div>
            </div>
            <div class="trophy-card animate-on-scroll">
                <div class="trophy-icon"><i class="fas fa-medal"></i></div>
                <span class="trophy-count">3</span>
                <div class="trophy-name" data-en="Saudi Super Cup" data-ar="كأس السوبر السعودي">كأس السوبر السعودي</div>
                <div class="trophy-years">2019, 2020, 2024</div>
            </div>
            <div class="trophy-card animate-on-scroll">
                <div class="trophy-icon"><i class="fas fa-globe-asia"></i></div>
                <span class="trophy-count">1</span>
                <div class="trophy-name" data-en="Asian Club Championship" data-ar="كأس آسيا للأندية">كأس آسيا للأندية</div>
                <div class="trophy-years">1998</div>
            </div>
            <div class="trophy-card animate-on-scroll">
                <div class="trophy-icon"><i class="fas fa-award"></i></div>
                <span class="trophy-count">1</span>
                <div class="trophy-name" data-en="Asian Super Cup" data-ar="كأس السوبر الآسيوي">كأس السوبر الآسيوي</div>
                <div class="trophy-years">1998</div>
            </div>
        </div>
    </section>

    <!-- History Section -->
    <section id="history">
        <div class="section-header animate-on-scroll">
            <span class="section-label" data-en="Legacy" data-ar="الإرث">الإرث</span>
            <h2 data-en="Club History" data-ar="تاريخ النادي">تاريخ النادي</h2>
            <p data-en="Key milestones in Al Nassr's glorious journey" data-ar="محطات بارزة في رحلة النصر المجيدة">محطات بارزة في رحلة النصر المجيدة</p>
        </div>

        <div class="timeline">
            <div class="timeline-item animate-on-scroll">
                <div class="timeline-content">
                    <h3 data-en="Foundation" data-ar="التأسيس">التأسيس</h3>
                    <p data-en="Al Nassr was founded in Riyadh in 1955 by Sheikh Abdulrahman bin Saeed. It quickly became one of the most popular clubs in Saudi Arabia." data-ar="تأسس نادي النصر في الرياض عام 1955 على يد الشيخ عبدالرحمن بن سعيد. أصبح سريعاً من أشهر الأندية في السعودية.">
                        تأسس نادي النصر في الرياض عام 1955 على يد الشيخ عبدالرحمن بن سعيد. أصبح سريعاً من أشهر الأندية في السعودية.
                    </p>
                </div>
                <div class="timeline-year">1955</div>
            </div>

            <div class="timeline-item animate-on-scroll">
                <div class="timeline-content">
                    <h3 data-en="First League Title" data-ar="أول بطولة دوري">أول بطولة دوري</h3>
                    <p data-en="Won the first Saudi Premier League title in the 1973-1974 season, marking the beginning of a golden era." data-ar="حقق النصر أول بطولة دوري له في موسم 1973-1974، بداية عهد من الإنجازات.">
                        حقق النصر أول بطولة دوري له في موسم 1973-1974، بداية عهد من الإنجازات.
                    </p>
                </div>
                <div class="timeline-year">1974</div>
            </div>

            <div class="timeline-item animate-on-scroll">
                <div class="timeline-content">
                    <h3 data-en="Asian Glory" data-ar="مجد آسيوي">مجد آسيوي</h3>
                    <p data-en="Won the Asian Club Championship and Asian Super Cup in 1998, becoming the first Saudi club to achieve this continental double." data-ar="توج النصر بكأس آسيا للأندية الأبطال وكأس السوبر الآسيوي عام 1998، ليصبح أول نادي سعودي يحقق هذا الثنائي القاري.">
                        توج النصر بكأس آسيا للأندية الأبطال وكأس السوبر الآسيوي عام 1998، ليصبح أول نادي سعودي يحقق هذا الثنائي القاري.
                    </p>
                </div>
                <div class="timeline-year">1998</div>
            </div>

            <div class="timeline-item animate-on-scroll">
                <div class="timeline-content">
                    <h3 data-en="Ronaldo Era" data-ar="عهد رونالدو">عهد رونالدو</h3>
                    <p data-en="Cristiano Ronaldo joined Al Nassr in January 2023, sparking a global revolution in the club's popularity and attracting world-class players." data-ar="انضم الأسطورة البرتغالية كريستيانو رونالدو للنصر في يناير 2023، مُحدثاً ثورة عالمية في شعبية النادي وجاذباً لاعبين من الطراز العالمي.">
                        انضم الأسطورة البرتغالية كريستيانو رونالدو للنصر في يناير 2023، مُحدثاً ثورة عالمية في شعبية النادي وجاذباً لاعبين من الطراز العالمي.
                    </p>
                </div>
                <div class="timeline-year">2023</div>
            </div>

            <div class="timeline-item animate-on-scroll">
                <div class="timeline-content">
                    <h3 data-en="League Dominance 2026" data-ar="تصدر الدوري 2026">تصدر الدوري 2026</h3>
                    <p data-en="Under coach Jorge Jesus, Al Nassr leads the Saudi Pro League with 76 points from 29 matches, 8 points clear of Al Hilal, aiming for the 10th league title." data-ar="تحت قيادة المدرب البرتغالي جورجي جيسوس، يتصدر النصر دوري روشن السعودي بـ 76 نقطة من 29 مباراة، بفارق 8 نقاط عن الهلال، متطلعاً للقب الدوري العاشر.">
                        تحت قيادة المدرب البرتغالي جورجي جيسوس، يتصدر النصر دوري روشن السعودي بـ 76 نقطة من 29 مباراة، بفارق 8 نقاط عن الهلال، متطلعاً للقب الدوري العاشر.
                    </p>
                </div>
                <div class="timeline-year">2026</div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-logo">
                <img src="https://kimi-web-img.moonshot.cn/img/upload.wikimedia.org/9b59d4be5331d550397d13f631091895fc4fc8ea.png" alt="Al Nassr Logo">
                <span data-en="Al Nassr FC" data-ar="نادي النصر السعودي">نادي النصر السعودي</span>
            </div>
            
            <div class="social-links">
                <a href="https://twitter.com/AlNassrFC" target="_blank" title="Twitter/X"><i class="fab fa-x-twitter"></i></a>
                <a href="https://instagram.com/alnassrfc" target="_blank" title="Instagram"><i class="fab fa-instagram"></i></a>
                <a href="https://youtube.com/alnassrfc" target="_blank" title="YouTube"><i class="fab fa-youtube"></i></a>
                <a href="https://tiktok.com/@alnassrfc" target="_blank" title="TikTok"><i class="fab fa-tiktok"></i></a>
            </div>

            <div class="footer-links">
                <a href="#home" data-en="Home" data-ar="الرئيسية">الرئيسية</a>
                <a href="#players" data-en="Players" data-ar="اللاعبين">اللاعبين</a>
                <a href="#matches" data-en="Matches" data-ar="المباريات">المباريات</a>
                <a href="#trophies" data-en="Trophies" data-ar="البطولات">البطولات</a>
                <a href="#history" data-en="History" data-ar="التاريخ">التاريخ</a>
            </div>

            <p data-en="Al Nassr Saudi Club - The Global Club © 2026" data-ar="نادي النصر السعودي - العالمي © 2026">نادي النصر السعودي - العالمي © 2026</p>
            <p style="margin-top: 0.5rem; font-size: 0.8rem; opacity: 0.6;" data-en="This website is for educational and entertainment purposes" data-ar="هذا الموقع للأغراض التعليمية والترفيهية">هذا الموقع للأغراض التعليمية والترفيهية</p>
        </div>
    </footer>

    <script>
        // Loading Screen
        window.addEventListener('load', () => {
            setTimeout(() => {
                document.getElementById('loadingScreen').classList.add('hidden');
            }, 1500);
        });

        // Language Toggle
        let currentLang = 'ar';
        function toggleLanguage() {
            currentLang = currentLang === 'ar' ? 'en' : 'ar';
            document.documentElement.lang = currentLang;
            document.documentElement.dir = currentLang === 'ar' ? 'rtl' : 'ltr';
            
            document.querySelectorAll('[data-en][data-ar]').forEach(el => {
                el.textContent = el.getAttribute('data-' + currentLang);
            });
            
            document.getElementById('langBtn').textContent = currentLang === 'ar' ? 'EN' : 'عربي';
            playSound();
        }

        // Theme Toggle
        let isDark = true;
        function toggleTheme() {
            isDark = !isDark;
            document.documentElement.setAttribute('data-theme', isDark ? 'dark' : 'light');
            document.getElementById('themeBtn').innerHTML = isDark ? '<i class="fas fa-moon"></i>' : '<i class="fas fa-sun"></i>';
            playSound();
        }

        // Sound Toggle
        let soundEnabled = true;
        function toggleSound() {
            soundEnabled = !soundEnabled;
            document.getElementById('soundBtn').innerHTML = soundEnabled ? '<i class="fas fa-volume-up"></i>' : '<i class="fas fa-volume-mute"></i>';
        }

        function playSound() {
            if (!soundEnabled) return;
            const audio = new Audio('data:audio/wav;base64,UklGRnoGAABXQVZFZm10IBAAAAABAAEAQB8AAEAfAAABAAgAZGF0YQoGAACBhYqFbF1fdJivrJBhNjVgodDbq2EcBj+a2teleR0NZKrk7rNsGgxJkNTsvXwkDk+L0O+0dSQPUIjN7LVyJQ1MiMzrsnMiDUyGzOuwdyQMTIfM6q12JgxMhszprnUkDEuGzOirdSQM');
            audio.volume = 0.1;
            audio.play().catch(() => {});
        }

        // Mobile Menu
        function toggleMobileMenu() {
            document.getElementById('navLinks').classList.toggle('active');
            playSound();
        }

        // Scroll Animation
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.animate-on-scroll').forEach(el => {
            observer.observe(el);
        });

        // Counter Animation
        function animateCounters() {
            const counters = document.querySelectorAll('.counter');
            counters.forEach(counter => {
                const target = parseInt(counter.getAttribute('data-target'));
                const duration = 2000;
                const step = target / (duration / 16);
                let current = 0;
                
                const updateCounter = () => {
                    current += step;
                    if (current < target) {
                        counter.textContent = Math.floor(current);
                        requestAnimationFrame(updateCounter);
                    } else {
                        counter.textContent = target;
                    }
                };
                
                const counterObserver = new IntersectionObserver((entries) => {
                    entries.forEach(entry => {
                        if (entry.isIntersecting) {
                            updateCounter();
                            counterObserver.unobserve(entry.target);
                        }
                    });
                });
                
                counterObserver.observe(counter);
            });
        }

        animateCounters();

        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                    document.getElementById('navLinks').classList.remove('active');
                }
            });
        });

        // Navbar Scroll Effect
        window.addEventListener('scroll', () => {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 100) {
                navbar.style.padding = '0.5rem 5%';
                navbar.style.boxShadow = '0 4px 20px rgba(0,0,0,0.3)';
            } else {
                navbar.style.padding = '0.8rem 5%';
                navbar.style.boxShadow = 'none';
            }
        });

        // Particles
        function createParticle() {
            const particle = document.createElement('div');
            particle.className = 'particle';
            particle.style.left = Math.random() * 100 + '%';
            particle.style.top = '100%';
            particle.style.animationDuration = (Math.random() * 10 + 10) + 's';
            particle.style.width = particle.style.height = (Math.random() * 6 + 2) + 'px';
            document.querySelector('.hero').appendChild(particle);
            setTimeout(() => particle.remove(), 20000);
        }

        setInterval(createParticle, 800);

        // Add click sound to all buttons
        document.querySelectorAll('button, a').forEach(btn => {
            btn.addEventListener('click', playSound);
        });
    </script>
</body>
</html>
