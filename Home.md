# Declare:
          RateLimiter RateLimiter = new RateLimiter();

# Initialize 1200 calls per 1 minute:
          RateLimiter.Add("REQUEST_WEIGHT", new RateLimiterType(1200, 60 * 1000));

# Before executing your **limited count** call:
            while (RateLimiter.Wait()) { Thread.Sleep(1000); }
this will block when the rate counter exceeds 99% of your max allowance within the period

# After Executing your call:
          RateLimiter.Use("REQUEST_WEIGHT");

### The system you are calling may update you with your new maximum allowance, so update it:
           RateLimiter.UpdateMax("REQUEST_WEIGHT", 666));
