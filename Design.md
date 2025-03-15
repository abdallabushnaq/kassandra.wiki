# data hierarchy

There is a one-to-many relation between every table and the next in the hierarchy.

1. **Product**, represents a product that you develop and release. It has a lifetime and a phaseout date
1. **Version**, every release of a product has a version. A version can be in development, released or abandoned. You can add a release to a version including a date, a tag and a binary artifact of the release.
1. **Project**, a team of people working on a feature or part of a product version. Has a start and end date. You develop a project in one or more sprints.
1. **Sprint**, a list of stories with work estimations and a start and end date for the development.
1. **Story**, represents a feature or part of a feature that needs to be developed.
1. **Task**, smallest managed work item of a project. Developers will estimate task effort and on a daily basis log their work and estimate the remaining work.


For the first version, we will use old fashion JPA relational database tables.

# Date and Time Representations
1. we store date and time in **OffsetdateTime** if we want to understand when something happened.
2. for legal purposes we use **LocalDate** to define the Date something happened, because it represents what the user experienced. E.g. when a user in Australia experiences Tuesday morning 8:00, at the same moment in time, a user in the USA will experience 17:00 Monday late afternoon.

## Modules

1. data layer and rest service
2. logical layer and rest interface
3. UI layer