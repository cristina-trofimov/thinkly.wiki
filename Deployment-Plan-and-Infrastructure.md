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


