# Assignment-No.-4-API-Testing

Project Overview

This project focuses on API functional testing using Postman and performance testing using Apache JMeter. The JSONPlaceholder public REST API is used for testing.

Tools Used

- Postman
- Apache JMeter 5.6.3
- JSONPlaceholder REST API

Part 1: API Testing (Postman)

The following HTTP methods were tested:

- GET – Retrieve all posts
- GET – Retrieve a single post
- POST – Create a new post
- PUT – Update an existing post
- DELETE – Delete a post

Postman test scripts were used to validate status codes, response time, and response data.

Part 2: Performance Testing (JMeter)

A basic load test was performed on:

"https://jsonplaceholder.typicode.com/posts"

Test Configuration:

- Threads (Users): 10
- Ramp-up Period: 5 seconds
- Loop Count: 5
- HTTP Method: GET

Performance Results:

- Total Samples: 50
- Average Response Time: 50 ms
- Minimum Response Time: 30 ms
- Maximum Response Time: 162 ms
- Error Rate: 0.00%
- Throughput: 10.5 requests/second

Repository Contents

- Postman Collection (JSON)
- Postman Environment (JSON)
- API Testing Report
- JMeter Test Plan ("JMeterTest.jmx")
- JMeter Performance Testing Report
- JMeter execution screenshot

Conclusion

The API was tested successfully using Postman and Apache JMeter. The JMeter test recorded 50 samples with a 0% error rate during the test run.

Note: JSONPlaceholder is a demo API. POST, PUT, and DELETE operations return simulated responses and do not permanently modify the database.
