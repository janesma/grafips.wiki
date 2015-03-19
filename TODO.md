| Feature                                   | Estimate (1-10 | Status      | Comments                                                                                     | User Requests |
| ---------------------------------         | -------------- | --------    | --------                                                                                     | ----          |
| Test with real games                      |              8 | in progress |                                                                                              |               |
| control over metrics rate                 |              6 |             |                                                                                              |               |
| save metrics data as text                 |              4 |             |                                                                                              | Ken Graunke   |
| bug: metrics drop on group switch         |              ? |             | this probably has to do with the gpu metrics api                                             |               |
| Analyze performance of publishers         |              4 |             |                                                                                              |               |
| Improve graph line smoothing              |              8 |             |                                                                                              |               |
| display memory consumption                |              5 |             |                                                                                              |               |
| Button to add graphs at runtime           |              6 |             | Right now, the number of buttons is fixed at 4                                               |               |
| Add screen shots to wiki                  |              1 |             |                                                                                              |               |
| bug: intermittent crash on launch         |              ? |             |                                                                                              |               |
| resize metric list width                  |              3 |             |                                                                                              |               |
| pause fips until grafips connects         |              1 |             |                                                                                              |               |
| add pause control                         |              7 |             |                                                                                              |               |
| Improve CPU Frequency metrics             |             10 |             | As per HW team, sysfs is not reliable.  A mechanism is needed to read MSRs.                  |               |
| Use RDTCS for timestamps                  |              3 | done        | metrics based on clock_gettime show variance that is not seen in gpu metrics                 |               |
| add argument to fips for port             |              2 | done        |                                                                                              |               |
| bug: resize furmark stops gpu metrics     |              5 | done        | wireframe also causes this, probably it's an overflow in the graph                           |               |
| implement dispatch mechanism              |              3 | done        | synmark crashes on glLinkProgram                                                             |               |
| Add longer description of metrics         |              3 | Done        |                                                                                              |               |
| Update GPU metrics to latest              |              3 | Done        | Robert Bragg fixed regressions, created HSW branches, some metrics are zero                  |               |
| rate-limit gpu metrics                    |              3 | Done        |                                                                                              |               |
| Improved detection of IP for subscription |              2 | Done        | the current mechanism uses MDNS (hostname.local).  This doesn't work if there is no network. |               |
