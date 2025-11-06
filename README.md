import React from 'react';

export default function Portfolio() {
  return (
    <div className="min-h-screen bg-white text-gray-800 font-sans">
      <div className="max-w-4xl mx-auto p-8">
        {/* Header / Hero */}
        <header className="flex flex-col md:flex-row md:items-center md:justify-between gap-4 mb-8">
          <div>
            <h1 className="text-3xl md:text-4xl font-semibold">Sandra Menon</h1>
            <p className="text-gray-600 mt-1">Software Engineer — Full‑Stack (React / Node.js)</p>
            <p className="text-sm text-gray-500 mt-2">Kannur, Kerala • 7708665398 • royzoera75@gmail.com</p>
          </div>
          <div className="mt-2 md:mt-0">
            <a href="#contact" className="inline-block bg-blue-600 text-white px-4 py-2 rounded-md text-sm">Contact</a>
          </div>
        </header>

        {/* About */}
        <section className="mb-8">
          <h2 className="text-xl font-medium mb-3">About</h2>
          <p className="text-gray-700 leading-relaxed">Results-driven Software Engineer with 5 years of experience in full-stack web and mobile application development. Skilled in JavaScript, React, Node.js, and cloud-based systems. Proven ability to design, develop, and deploy scalable applications while collaborating with cross-functional teams. Passionate about clean code, automation, and performance optimization.</p>
        </section>

        <div className="grid md:grid-cols-2 gap-6">
          {/* Skills */}
          <section className="bg-gray-50 p-6 rounded-lg shadow-sm">
            <h3 className="text-lg font-medium mb-4">Skills</h3>
            <div className="grid grid-cols-2 gap-2 text-sm text-gray-700">
              <div>
                <p className="font-semibold">Languages</p>
                <p>JavaScript, Python, Java, TypeScript</p>
              </div>
              <div>
                <p className="font-semibold">Frontend</p>
                <p>React.js, Redux, Next.js, HTML5, CSS3, Tailwind</p>
              </div>
              <div>
                <p className="font-semibold">Backend</p>
                <p>Node.js, Express.js, REST APIs, Django (basic)</p>
              </div>
              <div>
                <p className="font-semibold">Databases & DevOps</p>
                <p>MySQL, MongoDB, Postgres · AWS (EC2, S3, Lambda) · Docker · Jenkins</p>
              </div>
            </div>
          </section>

          {/* Quick Facts / Achievements */}
          <section className="bg-gray-50 p-6 rounded-lg shadow-sm">
            <h3 className="text-lg font-medium mb-4">Highlights</h3>
            <ul className="list-disc list-inside text-gray-700 text-sm space-y-2">
              <li>5 years experience building scalable web applications and SaaS dashboards</li>
              <li>Reduced API response time by 30% and improved deployment frequency by 40%</li>
              <li>Mentored junior developers and established team-wide coding standards</li>
              <li>“Best Performer” Award — TechVerse Solutions (2023)</li>
            </ul>
          </section>
        </div>

        {/* Experience */}
        <section className="mt-8">
          <h2 className="text-xl font-medium mb-4">Professional Experience</h2>

          <article className="mb-6">
            <div className="flex items-start justify-between">
              <div>
                <h3 className="font-semibold">Software Engineer</h3>
                <p className="text-sm text-gray-600">TechVerse Solutions Pvt. Ltd., Pune • Jan 2022 – Present</p>
              </div>
            </div>
            <ul className="mt-3 list-disc list-inside text-gray-700 text-sm space-y-2">
              <li>Designed and implemented RESTful APIs using Node.js and Express.js, reducing API response time by 30%.</li>
              <li>Developed front-end components with React.js and Redux for a SaaS dashboard serving 15K+ daily users.</li>
              <li>Integrated AWS S3 and Lambda for automated file uploads and background processing.</li>
              <li>Implemented CI/CD pipelines with Jenkins, improving deployment frequency by 40%.</li>
            </ul>
          </article>

          <article className="mb-6">
            <div className="flex items-start justify-between">
              <div>
                <h3 className="font-semibold">Full Stack Developer</h3>
                <p className="text-sm text-gray-600">NeoTech Digital Systems, Mumbai • Jul 2019 – Dec 2021</p>
              </div>
            </div>
            <ul className="mt-3 list-disc list-inside text-gray-700 text-sm space-y-2">
              <li>Built a full-stack e-commerce platform using MERN stack; implemented payment gateways and secure auth (JWT/OAuth).</li>
              <li>Migrated legacy PHP systems to Node.js microservices, improving uptime to 99.9%.</li>
              <li>Created reusable React components and established project structure to improve maintainability.</li>
            </ul>
          </article>

          <article>
            <div className="flex items-start justify-between">
              <div>
                <h3 className="font-semibold">Software Trainee</h3>
                <p className="text-sm text-gray-600">CodeZen Technologies, Pune • Jun 2018 – Jun 2019</p>
              </div>
            </div>
            <ul className="mt-3 list-disc list-inside text-gray-700 text-sm space-y-2">
              <li>Supported development of internal tools using Python and Flask; assisted in database design (MySQL).</li>
              <li>Wrote automated regression test scripts, reducing manual QA time by 20%.</li>
            </ul>
          </article>
        </section>

        {/* Projects */}
        <section className="mt-8">
          <h2 className="text-xl font-medium mb-4">Selected Projects</h2>
          <div className="space-y-4">
            <div className="p-4 border rounded-lg bg-white">
              <h4 className="font-semibold">Employee Management Portal</h4>
              <p className="text-sm text-gray-700 mt-1">MERN stack CRUD application with role-based access, document uploads to AWS S3, and JWT authentication.</p>
              <p className="text-xs text-gray-500 mt-2">Tech: React, Node.js, MongoDB, AWS S3, JWT</p>
            </div>

            <div className="p-4 border rounded-lg bg-white">
              <h4 className="font-semibold">Real-Time Chat Application</h4>
              <p className="text-sm text-gray-700 mt-1">Real-time communication with Socket.IO, custom emoji support, and file sharing features.</p>
              <p className="text-xs text-gray-500 mt-2">Tech: React, Socket.IO, Node.js</p>
            </div>

            <div className="p-4 border rounded-lg bg-white">
              <h4 className="font-semibold">E-commerce Admin Dashboard</h4>
              <p className="text-sm text-gray-700 mt-1">Admin interface with charts, tables, and analytics; role-based access control.</p>
              <p className="text-xs text-gray-500 mt-2">Tech: React, Node.js, Postgres</p>
            </div>
          </div>
        </section>

        {/* Education & Certifications */}
        <section className="mt-8 grid md:grid-cols-2 gap-6">
          <div className="bg-gray-50 p-6 rounded-lg">
            <h3 className="font-medium mb-2">Education</h3>
            <p className="text-sm text-gray-700">B.Tech in Computer Science Engineering — MIT College of Engineering, Pune (2014 – 2018)</p>
          </div>

          <div className="bg-gray-50 p-6 rounded-lg">
            <h3 className="font-medium mb-2">Certifications</h3>
            <ul className="text-sm text-gray-700 list-disc list-inside">
              <li>AWS Certified Developer – Associate (Fictional)</li>
              <li>React Developer Certificate – Meta / Coursera (Fictional)</li>
              <li>Node.js Microservices Bootcamp – Udemy (Fictional)</li>
            </ul>
          </div>
        </section>

        {/* Achievements */}
        <section className="mt-8">
          <h2 className="text-xl font-medium mb-3">Achievements</h2>
          <ul className="list-disc list-inside text-gray-700 text-sm">
            <li>“Best Performer” Award — TechVerse Solutions (2023)</li>
            <li>Automated build pipeline saved ~10 hours/week of manual deployment effort</li>
            <li>Reduced application load time from 5s to 1.5s using lazy loading and caching techniques</li>
          </ul>
        </section>

        {/* Contact */}
        <section id="contact" className="mt-8 bg-gray-50 p-6 rounded-lg">
          <h2 className="text-xl font-medium mb-3">Contact</h2>
          <p className="text-sm text-gray-700">Feel free to reach out for hiring, collaborations, or contract work.</p>
          <p className="text-sm text-gray-700 mt-3">Email: <a href="mailto:royzoera75@gmail.com" className="text-blue-600">royzoera75@gmail.com</a></p>
          <p className="text-sm text-gray-700">Phone: 7708665398</p>
        </section>

        <footer className="mt-10 text-center text-xs text-gray-500">© {new Date().getFullYear()} Sandra Menon — Built with care</footer>
      </div>
    </div>
  );
}
