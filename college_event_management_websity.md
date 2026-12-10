<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>College Events - CampusFest</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: Arial, sans-serif; background: #f4f4f4; color: #333; }

        header {
            background: #4a148c;
            color: white;
            text-align: center;
            padding: 30px 10px;
        }
        header h1 { font-size: 36px; }
        header p { margin-top: 8px; }

        nav {
            background: #ff6f00;
            text-align: center;
            padding: 12px;
        }
        nav a {
            color: white; text-decoration: none;
            margin: 0 15px; font-weight: bold;
        }
        nav a:hover { text-decoration: underline; }

        main { padding: 20px; max-width: 1000px; margin: auto; }

        section {
            background: white;
            padding: 20px;
            margin-bottom: 20px;
            border-radius: 10px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        h2 { color: #4a148c; margin-bottom: 12px; }

        .events {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }
        .card {
            background: #f9f0ff;
            border: 1px solid #ddd;
            border-radius: 8px;
            padding: 15px;
            width: 30%;
            min-width: 220px;
        }
        .card h3 { color: #ff6f00; margin-bottom: 8px; }
        .card p { font-size: 14px; margin-bottom: 6px; }
        .card button {
            background: #4a148c; color: white;
            border: none; padding: 8px 15px;
            border-radius: 5px; cursor: pointer;
            margin-top: 8px;
        }

        table { width: 100%; border-collapse: collapse; margin-top: 10px; }
        th, td { border: 1px solid #ccc; padding: 10px; text-align: center; }
        th { background: #4a148c; color: white; }

        label { display: block; margin-top: 10px; font-weight: bold; }
        input, select, textarea {
            width: 100%; padding: 9px;
            margin-top: 5px; border: 1px solid #ccc;
            border-radius: 5px;
        }
        .btn {
            background: #ff6f00; color: white;
            border: none; padding: 12px 25px;
            margin-top: 15px; cursor: pointer;
            border-radius: 5px; font-size: 16px;
        }

        footer {
            background: #4a148c; color: white;
            text-align: center; padding: 15px;
        }
    </style>
</head>
<body>

    <header>
        <h1>CampusFest 2026</h1>
        <p>College Event Management System | Your College Name</p>
        <p>Learn | Participate | Celebrate | Win</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#events">Events</a>
        <a href="#schedule">Schedule</a>
        <a href="#register">Register</a>
        <a href="#contact">Contact</a>
    </nav>

    <main>
        <section id="home">
            <h2>Welcome to CampusFest</h2>
            <p>CampusFest is our annual college fest with Technical, Cultural and Sports events. Students from all branches can participate and showcase their talent.</p>
            <ul>
                <li><b>Technical Events:</b> Hackathon, Coding, Paper Presentation</li>
                <li><b>Cultural Events:</b> Dance, Singing, Fashion Show</li>
                <li><b>Sports Events:</b> Cricket, Kabaddi, Badminton</li>
            </ul>
        </section>

        <section id="events">
            <h2>Upcoming Events</h2>
            <div class="events">
                <article class="card">
                    <h3>Hackathon</h3>
                    <p><b>Date:</b> 15 Dec 2026</p>
                    <p><b>Venue:</b> CSE Lab Block</p>
                    <p>Build a project in 12 hours in teams of 4.</p>
                    <button>View Details</button>
                </article>

                <article class="card">
                    <h3>Cultural Dance</h3>
                    <p><b>Date:</b> 16 Dec 2026</p>
                    <p><b>Venue:</b> Main Auditorium</p>
                    <p>Group and Solo Dance competition.</p>
                    <button>View Details</button>
                </article>

                <article class="card">
                    <h3>Cricket Tournament</h3>
                    <p><b>Date:</b> 17 Dec 2026</p>
                    <p><b>Venue:</b> College Ground</p>
                    <p>Inter-branch Cricket Championship.</p>
                    <button>View Details</button>
                </article>
            </div>
        </section>

        <section id="schedule">
            <h2>Event Schedule</h2>
            <table>
                <tr>
                    <th>Event</th>
                    <th>Date</th>
                    <th>Time</th>
                    <th>Venue</th>
                </tr>
                <tr>
                    <td>Hackathon</td>
                    <td>15 Dec 2026</td>
                    <td>9:00 AM</td>
                    <td>CSE Lab Block</td>
                </tr>
                <tr>
                    <td>Cultural Dance</td>
                    <td>16 Dec 2026</td>
                    <td>2:00 PM</td>
                    <td>Auditorium</td>
                </tr>
                <tr>
                    <td>Cricket Tournament</td>
                    <td>17 Dec 2026</td>
                    <td>10:00 AM</td>
                    <td>College Ground</td>
                </tr>
                <tr>
                    <td>Prize Distribution</td>
                    <td>18 Dec 2026</td>
                    <td>4:00 PM</td>
                    <td>Main Stage</td>
                </tr>
            </table>
        </section>

        <section id="register">
            <h2>Event Registration Form</h2>
            <form>
                <label>Full Name:</label>
                <input type="text" placeholder="Enter Your Name" required>

                <label>Roll Number:</label>
                <input type="text" placeholder="Enter Roll Number" required>

                <label>Branch:</label>
                <select>
                    <option>CSE</option>
                    <option>ECE</option>
                    <option>EEE</option>
                    <option>Mechanical</option>
                    <option>Civil</option>
                </select>

                <label>Year:</label>
                <select>
                    <option>1st Year</option>
                    <option>2nd Year</option>
                    <option>3rd Year</option>
                    <option>4th Year</option>
                </select>

                <label>Select Event:</label>
                <select>
                    <option>Hackathon</option>
                    <option>Cultural Dance</option>
                    <option>Singing</option>
                    <option>Cricket Tournament</option>
                    <option>Coding Contest</option>
                </select>

                <label>Phone Number:</label>
                <input type="tel" placeholder="Enter Phone Number" required>

                <label>Email:</label>
                <input type="email" placeholder="Enter Email" required>

                <label>Why do you want to join?</label>
                <textarea rows="3" placeholder="Write in short..."></textarea>

                <button class="btn" type="submit">Register Now</button>
            </form>
        </section>

        <section id="contact">
            <h2>Contact Us</h2>
            <p><b>Event Coordinator:</b> Charan Teja - CSE Dept</p>
            <p><b>Email:</b> campusfest@college.edu</p>
            <p><b>Phone:</b> 98765 43210</p>
            <p><b>Address:</b> Your College, Sangareddy, Telangana</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 CampusFest | College Event Management Website</p>
        <p>Made by 1st Year BTech Students</p>
    </footer>

</body>
</html>


<img width="1920" height="1280" alt="WhatsApp Image 2026-12-10 at 11 00 26 PM" src="https://github.com/user-attachments/assets/7f637aad-b303-4a6d-83a5-70d9b38c8c1a" />

