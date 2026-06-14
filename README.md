<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ayush Desai | Resume Portfolio</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Segoe UI',sans-serif;
    background:#eef2f7;
    color:#333;
    line-height:1.6;
}

.container{
    max-width:1200px;
    margin:40px auto;
    background:white;
    display:grid;
    grid-template-columns:320px 1fr;
    box-shadow:0 10px 30px rgba(0,0,0,0.1);
    border-radius:12px;
    overflow:hidden;
}

.sidebar{
    background:#2c3e50;
    color:white;
    padding:40px 30px;
}

.profile{
    text-align:center;
    margin-bottom:30px;
}

.profile img{
    width:140px;
    height:140px;
    border-radius:50%;
    object-fit:cover;
    border:4px solid white;
}

.profile h1{
    margin-top:15px;
    font-size:28px;
}

.profile p{
    color:#dcdcdc;
}

.section-title{
    margin-top:25px;
    margin-bottom:12px;
    font-size:18px;
    border-bottom:2px solid rgba(255,255,255,0.3);
    padding-bottom:5px;
}

.sidebar ul{
    list-style:none;
}

.sidebar li{
    margin-bottom:10px;
}

.main{
    padding:40px;
}

.main h2{
    color:#2c3e50;
    margin-bottom:15px;
    border-left:5px solid #3498db;
    padding-left:10px;
}

.main-section{
    margin-bottom:35px;
}

.card{
    background:#f8fafc;
    padding:18px;
    border-radius:8px;
    margin-top:12px;
}

.skills{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
    gap:15px;
}

.skill-box{
    background:#f1f5f9;
    padding:15px;
    border-radius:8px;
    text-align:center;
    font-weight:600;
}

.timeline{
    margin-top:15px;
}

.timeline-item{
    padding:15px;
    margin-bottom:15px;
    background:#f8fafc;
    border-left:4px solid #3498db;
    border-radius:5px;
}

.footer{
    text-align:center;
    margin-top:30px;
    color:#666;
    font-size:14px;
}

@media(max-width:900px){
    .container{
        grid-template-columns:1fr;
    }
}
</style>
</head>

<body>

<div class="container">

    <aside class="sidebar">

        <div class="profile">
            <h1>Ayush Desai</h1>
            <p>Electrical Engineering in EV Design & Technology</p>
        </div>

        <h3 class="section-title">Contact</h3>
        <ul>
            <li>Email: ayushdesai@email.com</li>
            <li>Phone: +91 XXXXX XXXXX</li>
            <li>Location: Karnataka, India</li>
        </ul>

        <h3 class="section-title">Personal Details</h3>
        <ul>
            <li>Branch: EEVDT</li>
            <li>Semester: 2nd Semester</li>
            <li>Nationality: Indian</li>
            <li>Languages: English, Hindi, Kannada</li>
        </ul>

        <h3 class="section-title">Hobbies</h3>
        <ul>
            <li>Listening to Music</li>
            <li>Reading Books</li>
            <li>Playing Games</li>
            <li>Learning New Technologies</li>
            <li>Exploring AI Applications</li>
        </ul>

        <h3 class="section-title">Strengths</h3>
        <ul>
            <li>Quick Learner</li>
            <li>Team Collaboration</li>
            <li>Problem Solving</li>
            <li>Adaptability</li>
            <li>Leadership Potential</li>
        </ul>

    </aside>

    <main class="main">

        <section class="main-section">
            <h2>Career Objective</h2>
            <div class="card">
                <p>
                    Dedicated and enthusiastic Electrical Engineering in EV Design
                    and Technology student currently pursuing the 2nd semester.
                    Passionate about emerging technologies, artificial intelligence,
                    electric vehicles, automation, and innovation. Seeking opportunities
                    to develop technical expertise, gain practical experience, and
                    contribute to impactful engineering projects while continuously
                    improving professional and personal skills.
                </p>
            </div>
        </section>

        <section class="main-section">
            <h2>Education</h2>

            <div class="timeline">

                <div class="timeline-item">
                    <h3>Bachelor of Engineering (EEVDT)</h3>
                    <p>
                        Currently pursuing Electrical Engineering in EV Design
                        and Technology.
                    </p>
                    <p>Semester: 2nd Semester</p>
                </div>

                <div class="timeline-item">
                    <h3>Academic Focus Areas</h3>
                    <p>
                        Electrical Systems, Engineering Mathematics, Basic Electronics,
                        Programming Fundamentals, Electric Vehicle Technology,
                        Artificial Intelligence Applications, and Sustainable Energy.
                    </p>
                </div>

            </div>
        </section>

        <section class="main-section">
            <h2>Technical Skills</h2>

            <div class="skills">
                <div class="skill-box">HTML</div>
                <div class="skill-box">CSS</div>
                <div class="skill-box">Basic Python</div>
                <div class="skill-box">Problem Solving</div>
                <div class="skill-box">Engineering Mathematics</div>
                <div class="skill-box">Presentation Skills</div>
                <div class="skill-box">Communication Skills</div>
                <div class="skill-box">AI Fundamentals</div>
            </div>

        </section>

        <section class="main-section">
            <h2>Projects</h2>

            <div class="timeline-item">
                <h3>Brain Inspired Daily Decision Assistant</h3>
                <p>
                    Developed a concept-based AI project designed to assist users
                    in making everyday decisions through intelligent analysis and
                    recommendation techniques inspired by human cognitive processes.
                </p>
            </div>

            <div class="timeline-item">
                <h3>Personal Portfolio Website</h3>
                <p>
                    Created a responsive web portfolio using HTML and CSS to showcase
                    personal information, academic achievements, technical skills,
                    and project experiences.
                </p>
            </div>

            <div class="timeline-item">
                <h3>Academic Presentations</h3>
                <p>
                    Prepared and presented technical seminars on Artificial Intelligence,
                    Cybersecurity, Engineering Applications, and Future Technologies.
                </p>
            </div>

        </section>

        <section class="main-section">
            <h2>Achievements</h2>

            <div class="card">
                <ul>
                    <li>Participated in technical seminars and engineering presentations.</li>
                    <li>Actively exploring Artificial Intelligence and EV technologies.</li>
                    <li>Developed foundational web development projects.</li>
                    <li>Continuously improving programming and analytical skills.</li>
                    <li>Engaged in collaborative academic and project activities.</li>
                </ul>
            </div>

        </section>

        <section class="main-section">
            <h2>Areas of Interest</h2>

            <div class="card">
                <p>
                    Artificial Intelligence, Machine Learning, Electric Vehicles,
                    Renewable Energy Systems, Web Development, Cybersecurity,
                    Engineering Design, Automation Technologies, Smart Systems,
                    and Future Mobility Solutions.
                </p>
            </div>

        </section>

        <section class="main-section">
            <h2>Personal Profile</h2>

            <div class="card">
                <p>
                    I am a motivated engineering student who enjoys learning new
                    technologies and applying knowledge to solve practical problems.
                    I believe in continuous learning, teamwork, discipline, and
                    innovation. My goal is to become a skilled engineer capable of
                    contributing to the advancement of technology and sustainable
                    engineering solutions.
                </p>
            </div>

        </section>

        <div class="footer">
            © 2026 Ayush Desai | Resume Portfolio Website
        </div>

    </main>

</div>

</body>
</html>