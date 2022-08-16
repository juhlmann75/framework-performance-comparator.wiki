Ran locally with `springboot-mvc-tomcat-java`. This is just notes for now of results, we can figure a better way to document this automated styles.

```
  execution: local
     script: dist/get-200-status-test.js
     output: -

  scenarios: (100.00%) 1 scenario, 10 max VUs, 40s max duration (incl. graceful stop):
           * default: 10 looping VUs for 10s (gracefulStop: 30s)


running (10.1s), 00/10 VUs, 100 complete and 0 interrupted iterations
default ✓ [======================================] 10 VUs  10s

     ✓ status is 200

     checks.........................: 100.00% ✓ 100      ✗ 0
     data_received..................: 15 kB   1.4 kB/s
     data_sent......................: 8.4 kB  828 B/s
     http_req_blocked...............: avg=182.03µs min=1µs    med=3µs    max=1.85ms   p(90)=181.7µs p(95)=1.76ms
     http_req_connecting............: avg=45.56µs  min=0s     med=0s     max=495µs    p(90)=42.5µs  p(95)=449.79µs
     http_req_duration..............: avg=12.43ms  min=1.55ms med=2.73ms max=102.44ms p(90)=13.18ms p(95)=101.67ms
       { expected_response:true }...: avg=12.43ms  min=1.55ms med=2.73ms max=102.44ms p(90)=13.18ms p(95)=101.67ms
     http_req_failed................: 0.00%   ✓ 0        ✗ 100
     http_req_receiving.............: avg=211.05µs min=20µs   med=155µs  max=1.49ms   p(90)=412.5µs p(95)=585.64µs
     http_req_sending...............: avg=36.48µs  min=6µs    med=15µs   max=358µs    p(90)=62.2µs  p(95)=197.59µs
     http_req_tls_handshaking.......: avg=0s       min=0s     med=0s     max=0s       p(90)=0s      p(95)=0s
     http_req_waiting...............: avg=12.18ms  min=1.39ms med=2.37ms max=102.07ms p(90)=13ms    p(95)=101.38ms
     http_reqs......................: 100     9.853944/s
     iteration_duration.............: avg=1.01s    min=1s     med=1s     max=1.1s     p(90)=1.01s   p(95)=1.1s
     iterations.....................: 100     9.853944/s
     vus............................: 10      min=10     max=10
     vus_max........................: 10      min=10     max=10
```