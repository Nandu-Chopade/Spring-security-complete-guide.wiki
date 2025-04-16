<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌐 Accessing Spring Security Endpoints from Frontend or Third-Party Clients</h1>
<p>This guide explains how to securely access your Spring Security-protected API endpoints from <strong>frontend apps (React, Angular, etc.)</strong> or <strong>third-party clients (mobile, external services)</strong>.</p>
<hr>
<h2>📦 Project Prerequisites</h2>
<ul>
<li>
<p>Spring Boot app with Spring Security already configured (refer to main guide).</p>
</li>
<li>
<p>Endpoints are protected — users must login to access them.</p>
</li>
<li>
<p>Cross-Origin Resource Sharing (CORS) and token-based authentication (JWT or Session) are required for external access.</p>
</li>
</ul>
<hr>
<h2>🔑 Option 1: Session-Based Login (Good for Web Forms)</h2>
<h3>1. ✳️ Enable CORS</h3>
<pre><code class="language-java">@Bean
public WebMvcConfigurer corsConfigurer() {
    return new WebMvcConfigurer() {
        @Override
        public void addCorsMappings(CorsRegistry registry) {
            registry.addMapping("/**")
                    .allowedOrigins("http://localhost:3000") // frontend URL
                    .allowedMethods("GET", "POST", "PUT", "DELETE")
                    .allowCredentials(true);
        }
    };
}
</code></pre>
<h3>2. ✅ Use Spring Security Login</h3>
<pre><code class="language-java">http.formLogin().loginProcessingUrl("/api/auth/login")
    .permitAll();
</code></pre>
<h3>3. 🌐 Frontend Call Example (React using Axios)</h3>
<pre><code class="language-javascript">axios.post('http://localhost:8080/api/auth/login', {
  username: 'user@example.com',
  password: 'password123'
}, {
  withCredentials: true
}).then(res =&gt; console.log(res));
</code></pre>
<h3>4. 🎯 Access Protected Endpoint</h3>
<pre><code class="language-javascript">axios.get('http://localhost:8080/api/user/data', {
  withCredentials: true
});
</code></pre>
<hr>
<h2>🔒 Option 2: JWT Token-Based Login (Recommended for APIs)</h2>
<h3>1. 🔐 Generate JWT Token on Login</h3>
<p>Use a custom login endpoint that issues JWT tokens.</p>
<h3>2. 📥 Frontend Login</h3>
<pre><code class="language-javascript">axios.post('http://localhost:8080/api/auth/login', {
  email: 'user@example.com',
  password: 'password123'
}).then(res =&gt; {
  localStorage.setItem('token', res.data.token);
});
</code></pre>
<h3>3. 🔄 Frontend Request to Secure Endpoint</h3>
<pre><code class="language-javascript">const token = localStorage.getItem('token');

axios.get('http://localhost:8080/api/user/data', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});
</code></pre>
<hr>
<h2>🔁 Backend JWT Filter (Example Snippet)</h2>
<pre><code class="language-java">public class JwtAuthenticationFilter extends OncePerRequestFilter {
  @Override
  protected void doFilterInternal(HttpServletRequest request,
                                  HttpServletResponse response,
                                  FilterChain filterChain) throws ServletException, IOException {
      String header = request.getHeader("Authorization");
      if (header != null &amp;&amp; header.startsWith("Bearer ")) {
          String token = header.substring(7);
          // Validate and set authentication context
      }
      filterChain.doFilter(request, response);
  }
}
</code></pre>
<hr>
<h2>🧪 Testing Tools</h2>
<ul>
<li>
<p><strong>Postman</strong>: Add <code inline="">Authorization: Bearer &lt;JWT&gt;</code> in Headers.</p>
</li>
<li>
<p><strong>Browser</strong>: Use session-based or JWT in localStorage.</p>
</li>
</ul>
<hr>
<h2>✅ Best Practices</h2>
<ul>
<li>
<p>Always enable HTTPS in production.</p>
</li>
<li>
<p>Set proper CORS headers (<code inline="">Access-Control-Allow-Origin</code>).</p>
</li>
<li>
<p>Store JWT in <strong>Memory</strong> or <strong>HttpOnly Cookie</strong> for security.</p>
</li>
<li>
<p>Refresh JWT token using refresh-token endpoint.</p>
</li>
</ul>
<hr>
<h2>📝 Summary</h2>

Use Case | Recommended Auth Method
-- | --
Browser / Web Form | Session Cookie
Mobile App / SPA (React) | JWT Token
External REST Client | JWT Token with CORS


<p>Let me know if you want the code for JWT implementation end-to-end or a React login page as a demo!</p></body></html><!--EndFragment-->
</body>
</html>