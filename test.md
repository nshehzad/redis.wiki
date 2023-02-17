import { Test, TestingModule } from '@nestjs/testing';
import { Cache } from 'cache-manager';
import { CustomCacheModule } from './custom-cache.module';
import { CACHE_MANAGER, Logger } from '@nestjs/common';

describe('CustomCacheModule', () => {
  let module: TestingModule;
  let cacheManager: Cache;
  let logger: Logger;

  beforeAll(async () => {
    module = await Test.createTestingModule({
      imports: [CustomCacheModule],
    }).compile();

    cacheManager = module.get<Cache>(CACHE_MANAGER);
    logger = module.get<Logger>(Logger);
  });

  it('should log a message when Redis error logging is configured', () => {
    const redisClient = {
      on: jest.fn(),
    };

    jest.spyOn(cacheManager.store, 'getClient').mockReturnValue(redisClient);

    const instance = module.get<CustomCacheModule>(CustomCacheModule);
    expect(logger.log).toHaveBeenCalledWith('Configuring Redis error logging...');
  });
});
