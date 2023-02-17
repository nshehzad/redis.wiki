import {
  CACHE_MANAGER,
  CacheModule,
  Inject,
  Logger,
  Module,
  OnModuleInit,
  Global,
  CacheModuleAsyncOptions,
} from '@nestjs/common';
import { Cache, Store } from 'cache-manager';
import * as redisStore from 'cache-manager-redis-store';
import { ConfigModule, ConfigService } from '@nestjs/config';
import Redis from 'redis';

interface RedisStore extends Store {
  name: 'redis';
  getClient: () => Redis.RedisClientType;
}
interface RedisCache extends Cache {
  store: RedisStore;
}

@Global()
@Module({
  imports: [
    CacheModule.registerAsync<CacheModuleAsyncOptions>({
      imports: [ConfigModule],
      inject: [ConfigService],

      useFactory: async (configService: ConfigService) => {
        if (
          configService.get('environment')?.toUpperCase() !== 'LOCAL' &&
          !configService.get('dragon_redis_password')
        ) {
          throw new Error(
            'CustomCacheModule: dragon_redis_password is undefined',
          );
        }
        /**
          Return in-memory cache for local development or configure redis for docker image.
        */
        return configService.get('environment')?.toUpperCase() === 'LOCAL'
          ? {
              store: 'memory',
            }
          : {
              store: redisStore,
              host: `redis-standard`,
              password: configService.get('dragon_redis_password'),
              port: 6379,
            };
      },
    }),
    Logger,
  ],

  providers: [Logger],
  exports: [CacheModule],
})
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

  async onModuleInit(): Promise<void> {
    try {
      this.logger.log('Clearing cache...');
      await this.cacheManager.reset();
    } catch (err) {
      this.logger.error('Unable to clear cache', err);
      throw err;
    }
  }
}
