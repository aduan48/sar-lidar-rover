# Resources to Get Started

**Key takeaway:** watch the free SLAM lectures, use the three open-source packages below, and borrow NIST's test ideas. Everything here is free.

## Learn the ideas
| Resource | What you get | Source |
|---|---|---|
| Cyrill Stachniss, *Robot Mapping* (SLAM) lectures, YouTube | A full university SLAM course: Kalman filters, scan matching, graph SLAM | [F18] — [playlist](https://www.youtube.com/playlist?list=PLgnQpQtFTOGQrZ4O5QzbIHgl3b1JHimN_) |
| StachnissLab *Mobile Sensing and Robotics* I & II | Sensors, motion, mapping basics | [F18] |
| *Probabilistic Robotics* (Thrun, Burgard, Fox) | The standard SLAM textbook. **Unverified:** I could not open the publisher's page. Check Colby's library | — |
| [HOW-LIDAR-WORKS.md](HOW-LIDAR-WORKS.md) | The short version, in this folder | — |

## Learn the tools
| Resource | What it's for | Source |
|---|---|---|
| [ROS 2 docs](https://docs.ros.org/en) | Install ROS 2, then do the beginner CLI and client-library tutorials | [F19] |
| [Nav2 docs](https://docs.nav2.org/) | Path planning for auto mode: "First-Time Robot Setup Guide" and "Navigating while Mapping (SLAM)" tutorial | [F17] |
| Arduino App Lab examples | How Bridge works between sketch and Python | [A10] |

## Code you'll use
| Package | Job | Source |
|---|---|---|
| [sllidar_ros2](https://github.com/Slamtec/sllidar_ros2) | Official RPLIDAR driver for ROS 2. Test with `ros2 launch sllidar_ros2 view_sllidar_a1_launch.py` | [F15] |
| [slam_toolbox](https://github.com/SteveMacenski/slam_toolbox) | Builds the map; can save it and keep extending it later | [F14] |
| [rf2o_laser_odometry](https://github.com/MAPIRlab/rf2o_laser_odometry) | Estimates motion from lidar alone; good for slipping tracks | [F16] |

## Search-and-rescue context
| Resource | Why read it | Source |
|---|---|---|
| [NIST Standard Test Methods for Response Robots](https://www.nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots) | How real rescue robots are tested and compared | [F12] |
| [DARPA Subterranean Challenge](https://www.darpa.mil/research/challenges/subterranean) | What state-of-the-art robot mapping for responders looks like; watch the final-event videos | [F13] |

## Colby College: people and places to reach out to
All checked online on 2026-12-01. People change roles, so confirm each name in the [Colby directory](https://www.colby.edu/people/people-directory/) before emailing. Names below come from public Colby pages.

**Places and equipment**
| What | Why it helps | How to reach it | Source |
|---|---|---|---|
| **Mule Works Innovation Lab** (makerspace on the Street in Miller Library) | Free 3D printing and laser cutting; ITS supplies materials free for students. Take their printer workshop to get certified, then print your decks and test coupons | [web.colby.edu/muleworks](https://web.colby.edu/muleworks/), muleworks@colby.edu. Hours listed as Sun–Thu 3–9 PM during the semester; confirm first | [C1], [C2] |
| **Davis Institute for Artificial Intelligence** | Colby's AI institute. Runs an 8-week Summer Bridges program (June 8 – July 31, 2026, with the Halloran Lab). A lidar-mapping, auto-explore rover fits its interests | [davisinstituteai.colby.edu](https://davisinstituteai.colby.edu/) | [C3] |
| **Davis Connects: Student Funding** | Lists Colby funding you can apply for (research, internships, projects) | [Student Funding page](https://davisconnects.colby.edu/funding/student-funding/) | [C4] |
| **All-College Fund for Special Student Projects** (Provost's office) | Can pay for project expenses like parts. Submit a written proposal at least two weeks before you need the money | Ask the Provost's office; described on the [Environmental Studies grants page](https://www.colby.edu/academics/departments-and-programs/environmental-studies/opportunities/student-research-grants/) | [C5] |
| **Colby AcademicWorks** | Searchable list of Colby scholarships and research funding | [colby.academicworks.com](https://colby.academicworks.com/) | [C6] |
| **Summer research + Undergraduate Summer Research Retreat** | Many students stay on campus as summer research assistants with faculty. A retreat each July is a place to present the rover | [Research and Creative Scholarship](https://www.colby.edu/academics/course-catalogue/academic-program/research-and-creative-scholarship/) | [C7] |

**Clubs**
| Group | Why it helps | Source |
|---|---|---|
| **Colby Robotics Club** | Teammates, shared tools, people who've wired motors before. Mule Life lists Naser Al Madi as advisor | [C8] |
| **Colby Formula Electric** | Builds an electric Formula SAE car. Good people to ask about batteries, motor power, and wiring | [C9] |

**Faculty to ask (for advice, an independent study, or summer research)**
| Who | Why | Source |
|---|---|---|
| **Naser Al Madi** (Computer Science) | Listed advisor of the Robotics Club; a natural first email | [C8] |
| **Stacy Doore** (Computer Science) | Worked with Colby's Boston Dynamics Spot robot and does autonomous-vehicle research. Confirm she's still at Colby | [C10] |
| **Caitrin Eaton** and **Ying Li** (Computer Science) | Named as robotics-related faculty in a Maine EPSCoR proposal. That document is undated, so check current roles | [C11] |
| **Physics department** | For help with electronics and power. I couldn't find a Colby physics machine or electronics shop online, so ask the department directly | — |

**How to ask (author suggestion):** keep the first email to 5 sentences: who you are, what the rover does, what you've built so far (link this repo or a photo), one specific question, and one specific ask (15 minutes of advice, printer access, or advising an independent study). Bring the [schematic](schematic.html) to the meeting.

**Off campus:** Colby Facilities or Security can give permission for a hallway or basement test course. Local fire departments and Maine emergency management can tell you what they'd want from a map like this, which is great material for your write-up. Contact organizations, not individual people.

## Suggested first week
1. Watch the first 2–3 Robot Mapping lectures [F18].
2. Install ROS 2 on your laptop (or in a Docker container) and do the turtlesim tutorial [F19].
3. Order the parts in [PARTS.md](PARTS.md). Lidar and motors first; Pololu items may be on backorder.

## Sources (Colby)
All accessed 2026-12-01.
- [C1] Mule Works Innovation Lab — https://web.colby.edu/muleworks/. Free makerspace in Miller Library; 3D printing, laser cutting, VR; workshop required before printing.
- [C2] Fabrication & Virtual Reality, Colby ITS — https://colby.teamdynamix.com/TDClient/1928/Portal/Requests/Service/33261/Fabrication-Virtual-Reality. Hours Sun–Thu 3:00–9:00 PM during active semesters.
- [C3] Davis Institute for Artificial Intelligence — https://davisinstituteai.colby.edu/. Founded 2021; Summer Bridges program June 8 – July 31, 2026.
- [C4] Student Funding, DavisConnects — https://davisconnects.colby.edu/funding/student-funding/.
- [C5] Student Research Grant Programs, Colby Environmental Studies — https://www.colby.edu/academics/departments-and-programs/environmental-studies/opportunities/student-research-grants/. Mentions the All-College Fund for Special Student Projects, managed by the Provost's office.
- [C6] Colby AcademicWorks — https://colby.academicworks.com/.
- [C7] Research and Creative Scholarship, Colby catalogue — https://www.colby.edu/academics/course-catalogue/academic-program/research-and-creative-scholarship/. Summer research assistants; Undergraduate Summer Research Retreat since 2008.
- [C8] Colby Robotics Club, Mule Life — https://mulelife.colby.edu/Robotics/. Advisor listed: Naser Al Madi.
- [C9] Colby Formula Electric, Mule Life — https://mulelife.colby.edu/CFE/.
- [C10] Meet Spot, Colby's New Agile Robot, Colby News — https://news.colby.edu/story/meet-spot-colbys-new-agile-robot/.
- [C11] Maxwell / Colby EPSCoR resource, UMaine — https://umaine.edu/epscor/resource/maxwell-colby. Undated proposal naming Ying Li and Caitrin Eaton (CS).
