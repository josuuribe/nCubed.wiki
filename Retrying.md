Core allows retrying over several tasks, in this section we are going to explain the ones related to process, databses and messaging. All of them have the same characteristics as _RetryPolicy_ class from _Enterprise Library TransientFaultHandling_  but using the values configured in the relevant configuration sections.

**Processes**

The configured values belong to retry process section, one example:

        public void RetryProcesses()
        {
            ProcessFixedRetry pfr = new ProcessFixedRetry();
            int i = 0;
            pfr.ExecuteAction(() =>
                {
                    if (i < 3)
                    {
                        i++;
                        throw new Exception("Retry " + i);
                    }
                });
        }


**Database**

The configured values belong to retry database section, one example:

        public void RetryDatabase()
        {
            SqlIncrementalRetry sql = new SqlIncrementalRetry();
            int i = 0;
            sql.ExecuteAction(() =>
            {
                if (i < 3)
                {
                    i++;
                    throw new TimeoutException("Retry " + i);
                }
            }});
        }

**Messaging**

The configured values belong to retry messaging section, one example:

        public void RetryMessaging()
        {
            MessagingRandomRetry messaging = new MessagingRandomRetry();
            int i = 0;
            messaging.ExecuteAction(() =>
            {
                if (i < 3)
                {
                    i++;
                    throw new Exception("Retry " + i);
                }
            });
            Assert.AreEqual(i, 3);
        }



