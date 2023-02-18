import { CustomCacheModule } from './CustomCacheModule';

describe('CustomCacheModule', () => {
  it('should clear cache on initialization', async () => {
    const mockCacheManager = {
      store: {
        getClient: jest.fn(() => ({
          on: jest.fn(),
        })),
      },
      reset: jest.fn(),
    };

    const mockLogger = {
      log: jest.fn(),
      error: jest.fn(),
    };

    const module = new CustomCacheModule(mockCacheManager, mockLogger);
    await module.onModuleInit();

    expect(mockCacheManager.reset).toHaveBeenCalled();
    expect(mockLogger.log).toHaveBeenCalledWith('Clearing cache...');
  });
});