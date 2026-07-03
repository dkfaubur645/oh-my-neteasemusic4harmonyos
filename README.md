一个鸿蒙平台的简易的第三方云音乐播放器

工程根目录在 entry/src/main/ets

```bash
ets/
├── common/                # 通用基础设施
│   ├── network/           # HttpClient, ApiConfig
│   ├── storage/           # SessionStore (cookie 持久化)
│   ├── error/             # ApiException
│   ├── ui/                # GlassSurface, AlbumCover, AutoScrollText, TwoLineTitle, PageLayout
│   └── util/              # Debouncer, SystemBarUtil, OrpheusUrlRouter, UserStateCleaner
├── entryability/          # EntryAbility (Stage 模型)
├── features/              # 领域功能,每个 feature 内部再分 data/domain/ui
│   ├── auth/              # 扫码登录 + 匿名登录 + 账号信息
│   ├── banner/            # 首页 Banner
│   ├── music/             # 歌曲播放核心(最大模块)
│   │   ├── service/PlayerEngine.ets
│   │   ├── data/api/      # SongApi, LikeApi, LikeListApi, DailyRecommendApi
│   │   ├── data/repository/SongRepositoryImpl.ets
│   │   ├── domain/        # Song, SongModels, repository 接口, usecase
│   │   ├── ui/component/  # MusicPlayerCard, SongList
│   │   ├── ui/mini/       # MiniPlayerBar, MiniPlayerGlassBar
│   │   ├── ui/background/ # PlayerBackgroundResolver
│   │   ├── playlist/      # 歌单 (recommend / highquality / detail / toplist)
│   │   ├── album/         # 专辑
│   │   └── artist/        # 歌手
│   ├── search/            # 搜索 + 热搜
│   └── mine/              # 我的页用户歌单 / 专辑 / 歌手订阅列表
└── pages/                 # 页面级组件,每个页面持有 NavDestination 入口
```

![](https://manual-1326430649.cos.ap-guangzhou.myqcloud.com/oh-my-neteasemusic-1.png)

![](https://manual-1326430649.cos.ap-guangzhou.myqcloud.com/oh-my-neteasemusic-2.png)
