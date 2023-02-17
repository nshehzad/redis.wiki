export class CustomCacheModule implements OnModuleInit {
  constructor(
    @Inject(CACHE_MANAGER) private readonly cacheManager: RedisCache,
    private readonly logger: Logger,
  ) {
    try {
      /**
        Check to see if getClient method exists to add redis logging. In-memory local development will not have getClient().
      */
      const redisClient = cacheManager.store?.getClient
        ? cacheManager.store.getClient()
        : null;
      if (!!redisClient) {
        this.logger.log('Configuring Redis error logging...');
        redisClient.on('error', (error) => {
          // handle error here
          this.logger.error(error);
        });
      }
    } catch (err) {
      this.logger.error('Unable to connect to Cache Client', err);
      throw err;
    }
  }