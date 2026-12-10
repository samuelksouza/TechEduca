# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS frontend with Node.js/Express/MySQL backend

## Users

Primary: Students supplementing formal education (university/high school) who need practical tech skills for the job market. Portuguese-speaking Brazilian market.

## Product Purpose

EduTech provides accessible, Portuguese-first technology education focused on practical skills (web development, basic computing, game development) that bridge the gap between academic theory and market demands. Success means students complete courses and can demonstrate real projects to employers.

## Positioning

Portuguese-first Brazilian market focus with practical, project-based curriculum. Unlike international platforms that are English-first or generic, EduTech's content, language, and pricing are built for Brazilian students from the ground up.

## Operating Context

Students discover courses via the website, browse course details, register/login to track progress, and contact the team for questions. Instructors provide support throughout the learning journey. Courses are delivered through a web platform with potential for video/content hosting.

## Capabilities and Constraints

- Course catalog with search/filter (client-side JSON)
- User authentication (register/login with bcrypt, sessions)
- Contact form with backend API
- MySQL database for user data
- Static assets served directly
- No payment integration yet
- No video hosting/CDN configured
- Server runs on port 3000 locally

## Brand Commitments

Name: EduTech (logo: "Edu" + "Tech" in orange)
Primary color: Blue #1a4db3
Accent color: Orange #ff6a00
Voice: Encouraging, practical, accessible Portuguese
No external brand guidelines documented

## Evidence on Hand

- 3 courses defined in Data/cursos.json with images in Images/
- 6 HTML pages (index, sobre, cursos, contato, login, cadastro)
- CSS design system in CSS/style.css
- Client-side JS for courses, contact, auth
- Express server with session auth and MySQL

## Product Principles

1. Portuguese-first: every word, price, and cultural reference serves Brazilian learners
2. Practical over theoretical: courses produce portfolio-ready projects, not just certificates
3. Accessible by default: WCAG 2.2 AA is the quality floor, not an afterthought
4. Instructor presence: human support distinguishes from pure self-serve platforms

## Accessibility & Inclusion

WCAG 2.2 AA compliance required. Current contrast failures (orange on blue, white on orange) must be fixed. Flat type hierarchy on sobre.html needs correction. Font choice should move beyond generic Arial fallback.