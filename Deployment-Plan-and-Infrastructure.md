> You should also have a deployment diagram and release strategy. You should also have a deployment plan and record.  
> Release to stakeholder (at each signoff)  
> Release to family and friends (get them to try it out)  
> Alpha release (release to stakeholder’s trusted clients)  
> Beta release (wider but still limited to a set of early users)  
> Full release (only exceptional teams will have a general release, but everyone should have a plan for the stakeholder to go forward with)

# Infrastructure Overview

## Hosting Environments

| Environment  | Frontend                   | Backend                   | Database             | Judge0           | Purpose                                      |
|-------------|----------------------------|----------------------------|----------------------|------------------|----------------------------------------------|
| Development | Local (npm dev)           | Local                     | Local PostgreSQL     | Local Docker     | Developer testing                            |
| Staging     | Netlify Branch Deploy     | Railway.app (staging)     | Railway PostgreSQL   | Railway Container| Pre-production & user acceptance testing     |
| Production  | Netlify                  | Railway.app (production)  | Railway PostgreSQL   | Railway Container| Live application ready for use               |

## Environment Variables Management


### Frontend (Netlify)
```
DATABASE_URL=redacted
GOOGLE_CLIENT_ID=redacted
BREVO_API_KEY=redacted
DEFAULT_SENDER_EMAIL=redacted
DEFAULT_SENDER_NAME=redacted
VITE_SUPABASE_URL=redacted
VITE_SUPABASE_ANON_KEY=redacted
VITE_PUBLIC_POSTHOG_KEY=redacted
VITE_PUBLIC_POSTHOG_HOST=redacted
VITE_BACKEND_URL=redacted
```


### Backend (Railway)
```
DATABASE_URL=redacted
GOOGLE_CLIENT_ID=redacted
BREVO_API_KEY=redacted
DEFAULT_SENDER_EMAIL=redacted
DEFAULT_SENDER_NAME=redacted
SUPABASE_URL=redacted
SUPABASE_ANON_KEY=redacted
JUDGE0_URL=redacted
JWT_SECRET_KEY=redacted
```

# Deployment Plan

To read about the Deployment Plan, refer to: [Deployment Plan and User Feedback](https://github.com/cristina-trofimov/thinkly/wiki/Deployment-Plan-and-User-Feedback)