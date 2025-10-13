> You should also have a deployment diagram and release strategy. You should also have a deployment plan and record. <br>
Release to stakeholder (at each signoff)
Release to family and friends (get them to try it out)
Alpha release (release to stakeholder’s trusted clients)
Beta release (wider but still limited to a set of early users)
Full release (only exceptional teams will have a general release, but everyone should have a plan for the stakeholder to go forward with)


<html><head></head><body><h1>Infrastructure Overview</h1>
<h2>Hosting Environments</h2>

Environment | Frontend | Backend | Database | Judge0 | Purpose
-- | -- | -- | -- | -- | --
Development | Local (npm dev) | Local  | Local PostgreSQL | Local Docker | Developer testing
Staging | Vercel Preview | Railway.app (staging) | Railway PostgreSQL | Railway Container | Pre-production & user acceptance testing
Production | Vercel | Railway.app (production) | Railway PostgreSQL | Railway Container | Live application ready for use 


<h2>Environment Variables Management</h2>
<h3>Frontend (Vercel)</h3>
<pre><code>VITE_API_URL=&lt;to be filled later&gt;
VITE_ENVIRONMENT=&lt;to be filled later&gt;
</code></pre>
<h3>Backend (Railway)</h3>
<pre><code>DATABASE_URL=&lt;to be filled later&gt;
JUDGE0_URL=&lt;to be filled later&gt;
SECRET_KEY=&lt;to be filled later&gt;
ENVIRONMENT=&lt;to be filled later&gt;
</code></pre>

<html><head></head><body><h1>Deployment Diagram</h1>
<img width="1201" height="1744" alt="image" src="https://github.com/user-attachments/assets/fb72191e-7367-4db4-b5ff-e8f24fde6727" />

<html><head></head><body><h1>Release Strategy</h1>
<p>Our release strategy follows a phased approach to ensure stability, gather feedback from our target community, and minimize risk. Each phase gradually expands our user base from internal stakeholders to the general public.</p>
<hr>
<h2>Phase 1: Internal Release (Stakeholder Signoffs)</h2>
<p><strong>Timeline</strong>: End of each iteration (every 2 weeks) <br>
<strong>Audience</strong>: stakeholders, Team Members (13 people)<br>
<strong>Purpose</strong>: Validate core functionality and ensure the platform meets the requirements</p>
<h3>Criteria for Signoff</h3>
<ul>
<li>[ ] All user stories from current sprint completed</li>
<li>[ ] No critical bugs for deployed features</li>
<li>[ ] Workflow tested and approved</li>
</ul>
<h3>Deployment</h3>
<ul>
<li><strong>Environment</strong>: Staging </li>
<li><strong>Access</strong>: Invitation-only via private link</li>
</ul>
<hr>
<h2>Phase 2: Alpha Release </h2>
<p><strong>Timeline</strong>: Release 2 - Due January 26th<br>
<strong>Audience</strong>: Around 20 SCS Concordia members (exec team, volunteers...)<br>
<strong>Purpose</strong>: Test with the core community who understand AlgoTime's purpose and can provide valuable feedback
</p>
<h3>Goals</h3>
<ul>
<li>Validate main functionalities with users familiar with AlgoTime's weekly format and competitions</li>
<li>Identify usability issues from organizer/admin perspective</li>
<li>Identify any gaps or missing features needed</li>
<li>Gather feedback on current workflow (survey on Google Form)</li>
</ul>
<h3>Deployment</h3>
<ul>
<li><strong>Environment</strong>: Production with limited access</li>
<li><strong>Access</strong>: Invitation-only, email whitelist</li>
</ul>
<hr>
<h2>Phase 3: Beta Release (Concordia Students)</h2>
<p><strong>Timeline</strong>: Iteration 10 - Due February 23rd<br>
<strong>Audience</strong>: Around 30 friends and peers in CS/SOEN programs at Concordia<br>
<strong>Purpose</strong>: Real-world validation with target users who represent typical AlgoTime participants</p>
<h3>Goals</h3>
<ul>
<li>Assess system performance and reliability under moderate load (~30 concurrent users)</li>
<li>Evaluate overall user experience (UX)</li>
<li>Gather feedback again on current workflow (survey on Google Form)</li>
</ul>
<h3>Deployment</h3>
<ul>
<li><strong>Environment</strong>: Production with limited access</li>
<li><strong>Access</strong>: Invitation-only, email whitelist</li>
</ul>
<hr>
<h2>Phase 4: Full Release (General Public)</h2>
<p><strong>Timeline</strong>: Release 3 - Due April 13th<br>
<strong>Audience</strong>: General public — particularly students and participants in SCS Concordia workshops.<br>
<strong>Purpose</strong>: Deliver a stable, fully functional version of Thinkly</p>
<h3>Deployment</h3>
<ul>
<li><strong>Environment</strong>:  Production (public access)</li>
<li><strong>Access</strong>: Public URL available to all users (no whitelist restrictions)</li>
</ul>
<h3>Launch Checklist</h3>
<ul>
<li>[ ] Stakeholder approval for public launch obtained</li>
<li>[ ] Frontend and backend build successfully deployed to production</li>
<li>[ ] User and organizer documentation complete</li>
<li>[ ] All critical and high-priority bugs resolved</li>
<li>[ ] Privacy policy and terms of service</li>
</ul>
<h3>Handoff Plan for SCS Concordia</h3>
<p>Since the team will be graduating, the platform will be handed off to SCS Concordia with:</p>
<ul>
<li>Complete documentation (deployment, troubleshooting, user guides)</li>
<li>Admin access and credentials</li>
<li>Railway/Vercel project ownership transfer</li>
<li>Basic maintenance guide for future volunteers</li>
</ul>
<hr>
<h2>Rollback Strategy (All Phases)</h2>
<p>In case of critical issues during any release phase:</p>
<ol>
<li><strong>Immediate Actions</strong>: Notify users, revert to previous stable deployment, document issue</li>
<li><strong>Communication</strong>: Share post-mortem with stakeholders and timeline for fix</li>
<li><strong>Recovery</strong>: Fix in staging, conduct regression testing, re-deploy the updated version</li>
</ol>
<hr>





