Redis is to be used for caching the practice as it happens.

When the practice finishes, redis should send all its data about the practice to postgres.

When a collection is clicked in practice mode, while configuration is being selected, redis should be storing the data for that collection from postgres.