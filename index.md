import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;

import java.io.IOException;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;

public class PortfolioServer {

    public static void main(String[] args) throws IOException {
        int port = 8080;
        HttpServer server = HttpServer.create(new InetSocketAddress(port), 0);

        // Serve the portfolio HTML page
        server.createContext("/", PortfolioServer::handleHome);

        // Handle contact form submission (POST /api/contact)
        server.createContext("/api/contact", PortfolioServer::handleContact);

        server.setExecutor(null);
        server.start();
        System.out.println("Portfolio server is running at: http://localhost:" + port);
        System.out.println("Press Ctrl+C to stop the server.");
    }

    private static void handleHome(HttpExchange exchange) throws IOException {
        byte[] response = HTML_CONTENT.getBytes(StandardCharsets.UTF_8);
        exchange.getResponseHeaders().set("Content-Type", "text/html; charset=UTF-8");
        exchange.sendResponseHeaders(200, response.length);
        try (OutputStream os = exchange.getResponseBody()) {
            os.write(response);
        }
    }

    private static void handleContact(HttpExchange exchange) throws IOException {
        if ("POST".equalsIgnoreCase(exchange.getRequestMethod())) {
            String body = new String(exchange.getRequestBody().readAllBytes(), StandardCharsets.UTF_8);
            System.out.println("New contact form submission received: " + body);

            String json = "{\"status\":\"ok\",\"message\":\"Message received by Java server!\"}";
            byte[] response = json.getBytes(StandardCharsets.UTF_8);
            exchange.getResponseHeaders().set("Content-Type", "application/json; charset=UTF-8");
            exchange.sendResponseHeaders(200, response.length);
            try (OutputStream os = exchange.getResponseBody()) {
                os.write(response);
            }
        } else {
            exchange.sendResponseHeaders(405, -1);
        }
    }

    private static final String HTML_CONTENT = """
            <!DOCTYPE html>
            <html lang="en" class="dark">
            <head>
              <meta charset="UTF-8" />
              <meta name="viewport" content="width=device-width, initial-scale=1.0" />
              <title>Raju Mondal | Operations Leader Portfolio</title>
              <script src="https://cdn.tailwindcss.com"></script>
              <script>
                tailwind.config = {
                  darkMode: 'class',
                  theme: {
                    extend: {
                      colors: {
                        navy: '#0F172A',
                        cyanAccent: '#06B6D4',
                        tealAccent: '#14B8A6',
                        emeraldAccent: '#10B981'
                      }
                    }
                  }
                }
              </script>
              <style>
                html { scroll-behavior: smooth; }
                .glass {
                  background: rgba(15, 23, 42, 0.72);
                  backdrop-filter: blur(12px);
                  border: 1px solid rgba(255, 255, 255, 0.1);
                }
                .light .glass {
                  background: rgba(255, 255, 255, 0.85);
                  border: 1px solid rgba(15, 23, 42, 0.1);
                }
                .details-content { display: none; }
                .details-content.open { display: block; }
              </style>
            </head>
            <body id="body" class="bg-slate-950 text-slate-100 font-sans transition-colors duration-300">

              <!-- Toast Notification -->
              <div id="toast" class="fixed bottom-5 right-5 z-50 hidden rounded-xl bg-cyan-500 px-5 py-3 text-sm font-semibold text-slate-950 shadow-2xl"></div>

              <!-- Navbar -->
              <header class="sticky top-0 z-40 glass">
                <div class="mx-auto flex max-w-6xl flex-wrap items-center justify-between gap-4 px-5 py-4">
                  <a href="#top" class="text-xl font-bold bg-gradient-to-r from-cyan-400 via-teal-400 to-emerald-400 bg-clip-text text-transparent">
                    Raju Mondal
                  </a>
                  <nav class="flex flex-wrap items-center gap-4 text-sm font-medium">
                    <a href="#experience" class="hover:text-cyan-400 transition">Experience</a>
                    <a href="#skills" class="hover:text-cyan-400 transition">Skills</a>
                    <a href="#education" class="hover:text-cyan-400 transition">Education</a>
                    <a href="#contact" class="hover:text-cyan-400 transition">Contact</a>
                    <button onclick="toggleTheme()" class="rounded-lg border border-slate-500/50 px-3 py-1.5 text-xs hover:border-cyan-400 transition">
                      🌓 Theme
                    </button>
                  </nav>
                </div>
              </header>

              <!-- Hero Section -->
              <section id="top" class="mx-auto max-w-6xl px-5 py-16 md:py-20">
                <div class="glass rounded-3xl p-8 md:p-12 shadow-2xl">
                  <span class="inline-block rounded-full bg-cyan-500/15 px-4 py-1 text-xs font-semibold uppercase tracking-wider text-cyan-400 border border-cyan-500/30">
                    Senior Executive (Team Leader) • 10+ Years Experience
                  </span>
                  <h1 class="mt-4 text-4xl font-extrabold tracking-tight md:text-6xl">
                    Raju <span class="bg-gradient-to-r from-cyan-400 via-teal-400 to-emerald-400 bg-clip-text text-transparent">Mondal</span>
                  </h1>
                  <p class="mt-4 max-w-2xl text-lg text-slate-300 light-text">
                    Results-driven Operations, Administration, Customer Experience & Team Management leader specializing in SLA/KPI compliance, Quality Assurance, Advanced Excel/MIS reporting, and AI-powered workflow automation.
                  </p>
                  <div class="mt-6 flex flex-wrap gap-3 text-sm">
                    <span class="rounded-lg bg-slate-800/80 px-3 py-2 text-slate-200">📍 Newtown, Kolkata, West Bengal</span>
                    <button onclick="copyText('raju.mondal.prof@gmail.com', 'Email')" class="rounded-lg bg-cyan-600/20 border border-cyan-500/40 px-3 py-2 text-cyan-300 hover:bg-cyan-500/30 transition">
                      📧 raju.mondal.prof@gmail.com (Copy)
                    </button>
                    <button onclick="copyText('+91 9475528115', 'Phone')" class="rounded-lg bg-teal-600/20 border border-teal-500/40 px-3 py-2 text-teal-300 hover:bg-teal-500/30 transition">
                      📞 +91 9475528115 (Copy)
                    </button>
                    <a href="https://www.linkedin.com/in/raju-mondal-50335a44/" target="_blank" class="rounded-lg bg-blue-600 px-4 py-2 font-semibold text-white hover:bg-blue-500 transition">
                      LinkedIn ↗
                    </a>
                  </div>
                </div>
              </section>

              <!-- Interactive Skills Filter -->
              <section id="skills" class="mx-auto max-w-6xl px-5 py-10">
                <h2 class="text-2xl font-bold text-cyan-400 mb-4">Core Competencies & Technical Skills</h2>
                <div class="flex flex-wrap gap-2 mb-6" id="skillFilters">
                  <button onclick="filterSkills('all', this)" class="filter-btn rounded-full bg-cyan-500 px-4 py-1.5 text-xs font-bold text-slate-950">All</button>
                  <button onclick="filterSkills('ops', this)" class="filter-btn rounded-full border border-slate-600 px-4 py-1.5 text-xs hover:border-cyan-400">Operations</button>
                  <button onclick="filterSkills('data', this)" class="filter-btn rounded-full border border-slate-600 px-4 py-1.5 text-xs hover:border-cyan-400">Excel & Data</button>
                  <button onclick="filterSkills('ai', this)" class="filter-btn rounded-full border border-slate-600 px-4 py-1.5 text-xs hover:border-cyan-400">AI & Automation</button>
                  <button onclick="filterSkills('hr', this)" class="filter-btn rounded-full border border-slate-600 px-4 py-1.5 text-xs hover:border-cyan-400">HR & Leadership</button>
                </div>
                <div class="flex flex-wrap gap-3" id="skillsGrid">
                  <span data-cat="ops" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-cyan-400">SLA & KPI Management</span>
                  <span data-cat="ops" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-cyan-400">Quality Assurance & RCA</span>
                  <span data-cat="ops" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-cyan-400">Warehouse & Inventory Control</span>
                  <span data-cat="ops" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-cyan-400">Vendor Management</span>
                  <span data-cat="data" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-teal-400">Advanced Excel (VLOOKUP, Pivot Tables)</span>
                  <span data-cat="data" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-teal-400">MIS & Dashboard Reporting</span>
                  <span data-cat="data" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-teal-400">Data Analysis & Validation</span>
                  <span data-cat="ai" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-emerald-400">AI Productivity Tools</span>
                  <span data-cat="ai" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-emerald-400">Office Productivity Automation</span>
                  <span data-cat="ai" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-emerald-400">Workflow Optimization</span>
                  <span data-cat="hr" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-cyan-400">Team Leadership (20+ Staff)</span>
                  <span data-cat="hr" class="skill-tag glass rounded-xl px-4 py-2 text-sm border-l-4 border-l-cyan-400">Recruitment & Onboarding</span>
                </div>
              </section>

              <!-- Expandable Experience Timeline -->
              <section id="experience" class="mx-auto max-w-6xl px-5 py-10">
                <h2 class="text-2xl font-bold text-teal-400 mb-2">Professional Experience</h2>
                <p class="text-sm text-slate-400 mb-6">Click any role to expand key responsibilities.</p>
                <div class="space-y-4">
                  <div class="glass rounded-2xl p-6 cursor-pointer" onclick="toggleRole(this)">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                      <h3 class="text-lg font-bold">Senior Executive (Team Leader) — Wow! Momo Foods Pvt. Ltd.</h3>
                      <span class="text-xs font-semibold text-emerald-400 bg-emerald-500/10 px-3 py-1 rounded-full">Mar 2026 – Present</span>
                    </div>
                    <div class="details-content open mt-3 text-sm text-slate-300 space-y-1">
                      <p>• Lead daily operational activities and supervise frontline teams.</p>
                      <p>• Monitor KPIs and operational dashboards to improve productivity and service quality.</p>
                      <p>• Coordinate with operations, inventory, warehouse, and support functions.</p>
                    </div>
                  </div>
                  <div class="glass rounded-2xl p-6 cursor-pointer" onclick="toggleRole(this)">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                      <h3 class="text-lg font-bold">Team Leader – Operations — Startek (Aegis)</h3>
                      <span class="text-xs font-semibold text-cyan-400 bg-cyan-500/10 px-3 py-1 rounded-full">Dec 2025 – Feb 2026</span>
                    </div>
                    <div class="details-content mt-3 text-sm text-slate-300 space-y-1">
                      <p>• Managed a team of 20+ customer service professionals.</p>
                      <p>• Achieved SLA and KPI targets through continuous monitoring and coaching.</p>
                      <p>• Improved reporting efficiency through workflow optimization and shift planning.</p>
                    </div>
                  </div>
                  <div class="glass rounded-2xl p-6 cursor-pointer" onclick="toggleRole(this)">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                      <h3 class="text-lg font-bold">Quality Specialist — Startek (Aegis)</h3>
                      <span class="text-xs font-semibold text-cyan-400 bg-cyan-500/10 px-3 py-1 rounded-full">Jun 2024 – Nov 2025</span>
                    </div>
                    <div class="details-content mt-3 text-sm text-slate-300 space-y-1">
                      <p>• Audited customer interactions for quality and compliance.</p>
                      <p>• Conducted Root Cause Analysis (RCA) and investigated escalations.</p>
                      <p>• Prepared quality scorecards and delivered performance training.</p>
                    </div>
                  </div>
                  <div class="glass rounded-2xl p-6 cursor-pointer" onclick="toggleRole(this)">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                      <h3 class="text-lg font-bold">Operations Executive — Startek (Aegis)</h3>
                      <span class="text-xs font-semibold text-cyan-400 bg-cyan-500/10 px-3 py-1 rounded-full">Oct 2021 – May 2024</span>
                    </div>
                    <div class="details-content mt-3 text-sm text-slate-300 space-y-1">
                      <p>• Managed back-office operations and high-volume customer data.</p>
                      <p>• Generated daily MIS reports and operational dashboards.</p>
                    </div>
                  </div>
                  <div class="glass rounded-2xl p-6 cursor-pointer" onclick="toggleRole(this)">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                      <h3 class="text-lg font-bold">Senior Operations Manager — Radhe Print Solutions Pvt. Ltd.</h3>
                      <span class="text-xs font-semibold text-cyan-400 bg-cyan-500/10 px-3 py-1 rounded-full">Mar 2019 – Oct 2021</span>
                    </div>
                    <div class="details-content mt-3 text-sm text-slate-300 space-y-1">
                      <p>• Directed production planning, warehouse, inventory, and nationwide dispatch.</p>
                      <p>• Managed banking sector vendor projects and procurement documentation.</p>
                    </div>
                  </div>
                </div>
              </section>

              <!-- Education & Certifications -->
              <section id="education" class="mx-auto max-w-6xl px-5 py-10 grid gap-5 md:grid-cols-2">
                <div class="glass rounded-2xl p-6">
                  <h2 class="text-xl font-bold text-emerald-400 mb-3">🎓 Education</h2>
                  <ul class="space-y-2 text-sm text-slate-300">
                    <li><strong>MBA (Management)</strong> — EIILM University (2014)</li>
                    <li><strong>BBA (Hons.)</strong> — West Bengal University of Technology (2012)</li>
                    <li><strong>Higher Secondary (Commerce)</strong> — W.B.C.H.S.E. (2009)</li>
                    <li><strong>Secondary School</strong> — W.B.B.S.E. (2006)</li>
                  </ul>
                </div>
                <div class="glass rounded-2xl p-6">
                  <h2 class="text-xl font-bold text-cyan-400 mb-3">📜 Certifications & Languages</h2>
                  <ul class="space-y-2 text-sm text-slate-300">
                    <li>✔️ Artificial Intelligence Fundamentals</li>
                    <li>✔️ Office Productivity Automation</li>
                    <li class="pt-2"><strong>Languages:</strong> English (Fluent) • Hindi (Fluent) • Bengali (Native)</li>
                  </ul>
                </div>
              </section>

              <!-- Validated Contact Form -->
              <section id="contact" class="mx-auto max-w-6xl px-5 py-10 mb-10">
                <div class="glass rounded-3xl p-8">
                  <h2 class="text-2xl font-bold text-emerald-400 mb-2">Get in Touch</h2>
                  <p class="text-sm text-slate-400 mb-6">Send a message directly to the Java backend server.</p>
                  <form id="contactForm" class="grid gap-4 md:grid-cols-2" onsubmit="submitContact(event)">
                    <input id="cName" type="text" required placeholder="Your Name" class="rounded-xl bg-slate-900 border border-slate-700 px-4 py-3 text-sm outline-none focus:border-cyan-400" />
                    <input id="cEmail" type="email" required placeholder="Your Email" class="rounded-xl bg-slate-900 border border-slate-700 px-4 py-3 text-sm outline-none focus:border-cyan-400" />
                    <textarea id="cMsg" rows="4" required placeholder="Your Message" class="md:col-span-2 rounded-xl bg-slate-900 border border-slate-700 px-4 py-3 text-sm outline-none focus:border-cyan-400"></textarea>
                    <button type="submit" class="md:col-span-2 rounded-xl bg-gradient-to-r from-cyan-500 to-emerald-500 py-3 font-bold text-slate-950 hover:opacity-90 transition">
                      Send Message
                    </button>
                  </form>
                </div>
              </section>

              <footer class="border-t border-slate-800 py-6 text-center text-xs text-slate-500">
                © 2026 Raju Mondal • Served by Java HttpServer
              </footer>

              <script>
                function showToast(msg) {
                  const t = document.getElementById('toast');
                  t.textContent = msg;
                  t.classList.remove('hidden');
                  setTimeout(() => t.classList.add('hidden'), 3500);
                }

                function toggleTheme() {
                  const body = document.getElementById('body');
                  document.documentElement.classList.toggle('light');
                  body.classList.toggle('bg-slate-950');
                  body.classList.toggle('bg-slate-100');
                  body.classList.toggle('text-slate-100');
                  body.classList.toggle('text-slate-900');
                }

                function copyText(text, label) {
                  navigator.clipboard.writeText(text).then(() => showToast(label + ' copied: ' + text));
                }

                function filterSkills(cat, btn) {
                  document.querySelectorAll('.filter-btn').forEach(b => {
                    b.classList.remove('bg-cyan-500', 'text-slate-950', 'font-bold');
                    b.classList.add('border', 'border-slate-600');
                  });
                  btn.classList.add('bg-cyan-500', 'text-slate-950', 'font-bold');
                  btn.classList.remove('border', 'border-slate-600');

                  document.querySelectorAll('.skill-tag').forEach(tag => {
                    tag.style.display = (cat === 'all' || tag.dataset.cat === cat) ? 'inline-block' : 'none';
                  });
                }

                function toggleRole(card) {
                  const content = card.querySelector('.details-content');
                  content.classList.toggle('open');
                }

                async function submitContact(e) {
                  e.preventDefault();
                  const payload = {
                    name: document.getElementById('cName').value.trim(),
                    email: document.getElementById('cEmail').value.trim(),
                    message: document.getElementById('cMsg').value.trim()
                  };
                  try {
                    const res = await fetch('/api/contact', {
                      method: 'POST',
                      headers: { 'Content-Type': 'application/json' },
                      body: JSON.stringify(payload)
                    });
                    if (res.ok) {
                      showToast('Message sent successfully!');
                      document.getElementById('contactForm').reset();
                    } else {
                      showToast('Error sending message.');
                    }
                  } catch (err) {
                    showToast('Could not reach the Java server.');
                  }
                }
              </script>
            </body>
            </html>
            """;
}
