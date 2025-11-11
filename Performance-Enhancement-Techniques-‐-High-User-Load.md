## Caveat
Since our expected user count is relatively low, we will use our load testing tool (Locust) to see if there is a real performance gain from caching or async job queueing.

## Problem Definition

Our load requirements are clear and specified. At the time of writing, Thinkly is expected to support 100-200 concurrent users, particularly during competitions and large AlgoTime sessions.

Given our expectations of user count, we anticipate the most extreme concurrent use of features will surround competition questions (as well as AlgoTime questions for large sessions). In these cases, competition participants (expected 100) will all try to view the same bank of questions, possibly several times each. They will also be able to submit the questions at the same time. Therefore, our biggest concerns are surrounding:
* Rendering a specific question page and viewing the question
  * Expecting a bottleneck at the database access in the backend while trying to get_competition_question(question_id)
* Submitting a solution to Judge0 and receiving a response
  * Expecting a bottleneck in our Thinkly Judge0 microservice

Given our assumptions of user counts, we do not anticipate any load issues on the admin/dashboard side since there will be a very small number of admin users using the service at any given moment (<20). However, admins will also make database accesses, which can affect the overall performance of the server.

## Backend Caching

To combat the bottleneck in question access, we will use backend caching. Since a question is similar regardless of the user, this is an easy thing to cache. The caching service we have chosen to use is Redis, which works natively with FastAPI.

The only caveat for backend caching is to consider the situation where a question is changed. This could be because halfway through a competition, a question contained an error or needed to be removed/invalidated. In this case, any cache entry related to that question would need to be manually cleared, since it could compromise the integrity of the competition if different participants see the updated question at different times.

Redis supports manual cache clearing. Additionally, Redis runs on a separate container from our backend, which means we can run multiple backend workers to support higher loads in extreme cases, without needing multiple caches. It fits nicely into our plan for a microservice architecture.

## Frontend Caching

At the moment, we are not looking to support frontend caching. However, if we notice that frontend loading becomes an issue, we can explore options in the future. The option we have looked at most closely is TanStack Query (TSQ).

## Asynchronous Job Queue

To ensure fast solution submission, the public API endpoints will not directly submit to the Judge0 service. Instead, they will submit to a job queue service that will return a job_queue_id immediately. The frontend can poll this job_queue_id every few seconds to see when the result has been processed. Once it returns "Completed" instead of "Pending", that's the frontend's cue to ask the backend for the result of the job.

The service we are planning on using for this job queue service is Celery. It is standard in Python and works natively with FastAPI.

This service is a more involved setup than the other performance improvement systems. Additionally, we are planning on waiting until the Thinkly Judge0 microservice is set up before setting up the asynchronous job queue.

## Pagination

We can use pagination to only load the first _n_ questions for the list of all questions, as well as the top _n_ competitions from the list of all prior competitions.
This can be generalized to a "PaginatedList" component or hook in the frontend that we can write ourselves, and a maxItems parameter for backend fetches. This doubles as a quality of life feature to avoid long scrollbars and also reduces the load times since we only need to fetch _n_ items from long lists.

## Additional Resources
* [Redis with FastAPI](https://redis.io/learn/develop/python/fastapi#caching-data-with-redis)
* [Celery](https://docs.celeryq.dev/en/stable/getting-started/index.html)