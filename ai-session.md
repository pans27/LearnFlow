## 1. AI suggested locking course row when ever we create or update announcements

### Prompt

> announcements are changes to announcement table, why does it need a course lock? posting new announcement shouldn't change updated_at of a course, as the course itself wasn't changed

### AI Response

The course lock prevents announcement writes from racing with course archiving or enrollment changes.

For example, without the lock, an instructor could pass the permission check, then have the course archived before the announcement is inserted.

`SELECT ... FOR UPDATE` **locks the course row without updating it**. It does not change the course’s `updated_at`; that trigger runs only on an actual `UPDATE`.

Creating an announcement therefore changes only the announcement table. The course lock coordinates concurrent operations.

### What Your Team Did With It

- Rejected the implication that independent content writes should serialize all work in a course.
- Preserved atomic bulk membership operations and last-active-administrator protection. Relevant code is in `Backend/src/db/admin.ts`, `Backend/src/db/assignments.ts`, `Backend/src/db/quizzes.ts`, and `Backend/src/db/extraction.ts`.
- Verified behaviour using integration tests for bulk rollback, concurrent administrator changes, bounded quiz attempts, and simultaneous assignment submissions. The final-report verification run passed all 92 backend tests.

## 2. AI originally suggested using a separate process for pdf parsing

### Prompt

> can we have it as part of backend, but just different thread type of idea?

### AI Response

Yes. We can start the runner alongside Express in the same Node process. It polls in the background while Express handles requests, and both shut down together.

That’s a background task, though—not a separate thread. Database and S3 operations are asynchronous, but CPU-heavy PDF parsing could block API requests. For parsing, we can use Node’s worker_threads to keep that work off the API thread.

For LearnFlow, a reasonable setup is:
- Start the extraction runner from server.ts.
- Keep database/S3 coordination in the asynchronous runner.
- Run PDF parsing in a worker thread when the processor is implemented.
- Stop new jobs during shutdown, finish current work, then close the database.
We can keep startup commented out with a TODO until processing is ready. The existing job queue and runner can stay largely unchanged.

### What Your Team Did With It

- Decided to use the idea of `worker_threads` and setup AI suggested, and implemented the structure today.
- Verified the real Node 24 thread path, failure/timeout behavior, sample-PDF text extraction, and database job transitions through `pdf-thread.test.ts`, `pdf-parser.test.ts`, `extraction-runner.test.ts`, and `extraction.integration.test.ts`. Tests mock AWS access; live S3 access is a separate verification step.