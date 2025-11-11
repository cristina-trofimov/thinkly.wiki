For our load testing, we are using Locust. This is very important for Thinkly, since during competitions, we expect to have a much higher density of concurrent users than during AlgoTime or any other time.

## To run Locust:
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

3. Run the following command from the `load_tests/` directory
```bash
python -m locust -f locustfile.py --host=localhost:5173 # Replace host with the frontend for frontend load_testing or the backend to test the API directly
```

4. The command should output something like `localhost:8081` where the web interface is located. Open it in your browser where you can choose the correct number of users and ramp up speed. Graphs can be found in the `CHARTS` tab after starting a test.

## Adding tests
1. Open the file `./locustfile.py`
2. Add possible "tasks" a single user might perform using the `@task(n)` annotation. The parameter _n_ makes the user _n_ times more likely to perform that action. Using just `@task` is equivalent to writing `@task(1)`.

> [!NOTE]
> More information on making tasks can be found in the [Locust documentation](https://docs.locust.io/en/stable/writing-a-locustfile.html)

## Additional Resources
* [Writing a Locustfile](https://docs.locust.io/en/stable/writing-a-locustfile.html)
* [Running a test using the Locust web UI](https://docs.locust.io/en/stable/quickstart.html#locust-s-web-interface)