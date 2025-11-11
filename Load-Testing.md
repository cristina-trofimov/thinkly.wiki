For our load testing, we are using Locust. This is very important for Thinkly, since during competitions, we expect to have a much higher density of concurrent users than during AlgoTime or any other time.

## To use Locust:
1. Navigate to the `load_test/` directory at the root of the project.
```bash
cd load_test/
```
2. Use `pip` to install the Locust from the `requirements.txt` file.
```bash
pip install -r requirements.txt
```
> [!NOTE]
> You may want to use a virtual environment before installing Locust.
3. Open the file `./locustfile.py`
4. Add possible "tasks" a single user might perform using the `@task(n)` annotation. The parameter _n_ makes the user _n_ times more likely to perform that action. Using just `@task` is equivalent to writing `@task(1)`.
> [!NOTE]
> More information on making tasks can be found in the [Locust documentation](https://docs.locust.io/en/stable/writing-a-locustfile.html)

## Additional Resources
* [Locust documentation](https://docs.locust.io/en/stable/writing-a-locustfile.html)