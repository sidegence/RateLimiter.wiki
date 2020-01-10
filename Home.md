Declare:
          `  RateLimiter RateLimiter = new RateLimiter();`

Initialize:
          `  RateLimiter.Add("REQUEST_WEIGHT", new RateLimiterType(1200, 60 * 1000));`

Before executing a **limited count** call on your code, blocks until ok:

           ` while (RateLimiter.Wait())`
            `{`
                `Thread.Sleep(1000);`
            `}`

After Executing:
          ` RateLimiter.Use("REQUEST_WEIGHT");`

The system you are calling may update you with your new maximum allowance, so update it:
           ` RateLimiter.UpdateMax("REQUEST_WEIGHT", 666));`
