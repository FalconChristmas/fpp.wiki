# FPP Architectural Diagrams

## System Overview

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                               FPP Daemon Architecture                          │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │                         Main Event Loop                              │  │
│   │                    (EPoll/kqueue - 10ms/50ms)                        │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                              │                                               │
│         ┌────────────────────┼────────────────────┬────────────────────┐   │
│         │                    │                    │                    │   │
│         ▼                    ▼                    ▼                    ▼   │
│   ┌─────────┐         ┌─────────┐         ┌─────────┐         ┌─────────┐│
│   │ Command │         │  Player │         │Sequence │         │Scheduler││
│   │ Manager │         │Instance │         │Instance │         │Instance ││
│   └────┬────┘         └────┬────┘         └────┬────┘         └────┬────┘│
│        │                   │                   │                   │      │
│        │         ┌─────────┼──────────────────┼───────────────────┼──────┘│
│        │         │         │                   │                   │       │
│        ▼         ▼         ▼                   ▼                   ▼       │
│   ┌─────────┐   ┌─────────┐         ┌─────────┐         ┌─────────┐       │
│   │ Plugin  │   │MultiSync│         │Channel  │         │  E1.31  │       │
│   │ Manager │   │         │         │Output   │         │ Bridge  │       │
│   └─────────┘   └─────────┘         │Thread   │         └─────────┘       │
│                                     └─────────┘                             │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Data Flow: From FSEQ to Channel Output

```
┌─────────────────┐
│ FSEQ File on    │
│ Disk            │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│ ReadFramesLoop()              [Background Thread]       │
│  - FSEQFile::getFrame()      (decompress zstd/zlib)     │
│  - Cache frames into frameCache                         │
└────────────────┬────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────┐
│ ReadSequenceData()          [Channel Output Thread]     │
│  - data->readFrame()                                      │
│  - Write to m_seqData (8MB buffer)                      │
└────────────────┬────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────┐
│ ProcessSequenceData(int ms)                             │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 1. Bridge/E1.31 Merge                           │   │
│  │    memcpy non-expired m_bridgeData → m_seqData  │   │
│  └─────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 2. PluginManager::modifySequenceData()          │   │
│  │    ChannelDataPlugins modify sequence           │   │
│  └─────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 3. OverlayEffects()                             │   │
│  │    Legacy effects                               │   │
│  └─────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 4. SDLOutput::ProcessVideoOverlay()             │   │
│  │    Video overlay processing                     │   │
│  └─────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 5. PixelOverlayManager::doOverlays()            │   │
│  │    - Flush dirty buffers                        │   │
│  │    - Apply sub-models (children first)          │   │
│  │    - Apply regular models (blend modes)         │   │
│  └─────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 6. ChannelTester::OverlayTestData()             │   │
│  │    Test pattern overlay                         │   │
│  └─────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 7. PluginManager::modifyChannelData()           │   │
│  │    Final plugin modifications                   │   │
│  └─────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 8. PrepareChannelData()                         │   │
│  │    Output processors chain:                     │   │
│  │    Remap → SetValue → Brightness → ColorOrder   │   │
│  │    HoldValue → ThreeToFour → OverrideZero → Fold│   │
│  │    ClampValue → ScaleValue                      │   │
│  │    Each output's PrepData()                     │   │
│  └─────────────────────────────────────────────────┘   │
└────────────────┬────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────┐
│ SendSequenceData()                                      │
│  - Execute frame-triggered commands from FSEQ headers │
│  - SendChannelData(m_seqData)                         │
│    for each ChannelOutput:                            │
│      output->SendData(m_seqData + startChannel)       │
└────────────────┬────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────┐
│ Channel Output Plugins (41+)                            │
│  - UDPOutput            - E1.31 sender                  │
│  - ArtNet             - ArtNet sender                   │
│  - KiNet              - KiNet sender                    │
│  - DDP              - DDP sender                        │
│  - BBB48String        - Bit-banged GPIO (BBB)           │
│  - rpi_ws281x         - WS2811 driver (Pi)              │
│  - RGBMatrix          - SPI framebuffer (Pi)            │
│  - MQTTOutput         - MQTT remote control             │
└─────────────────────────────────────────────────────────┘
```

## E1.31 Bridge Data Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    UDP Packets Arrive                                 │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    EPollManager                                       │
│                    Detects readable FDs                               │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│              Bridge_ReceiveE131Data()                                 │
│              - Uses recvmmsg() for batch receive                      │
│              - MAX_MSG = 64 packets                                   │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│              Bridge_StoreData()                                       │
│              - Parse E1.31 header                                     │
│              - Extract universe, sequence #, DMX data               │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│              SetBridgeData()                                          │
│              - Thread-safe write                                      │
│              - m_bridgeData[startChannel:start+len] = packetData    │
│              - timestamp = packetTime + 1000ms expiry               │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│              sequence->SetBridgeData()                                │
│              - Mark as "dirty" for merge                              │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│              During ProcessSequenceData (Step 1):                     │
│              memcpy non-expired bridge data into m_seqData          │
│                                                                             │
│              for (int i = start; i < start + length; i++) {              │
│                  if (m_bridgeDataExpiry[i] > now) {                      │
│                      memcpy(&m_seqData[i], &m_bridgeData[i], 3);         │
│                  }                                                       │
│              }                                                           │
└─────────────────────────────────────────────────────────────────────────┘
```

## Pixel Overlay System

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PixelOverlayModel                                  │
│                                                                             │
│  ┌──────────────────────────────┐  ┌──────────────────────────────┐   │
│  │  Overlay Buffer              │  │  Channel Data Buffer         │   │
│  │  /FPP-Model-Overlay-Buffer-  │  │  /FPP-Model-Data-            │   │
│  │  {name}                      │  │  {name}                      │   │
│  │  Full RGB image              │  │  Sparse channel-mapped       │   │
│  │  (width * height * 3 bytes)  │  │  output                    │   │
│  │                              │  │                              │   │
│  │  Dirty flag: bit 0 of        │  │  Dirty flag:                 │   │
│  │  overlayBufferData->flags    │  │  volatile bool dirtyBuffer   │   │
│  └──────────────────────────────┘  └──────────────────────────────┘   │
└──────────────────────────┬───────────────────┬────────────────────────┘
                           │                   │
                           │                   │
                           ▼                   ▼
              ┌──────────────────────────────────────────┐
              │        Effect Update Thread              │
              │        ("FPP-OverlayME")                 │
              │                                          │
              │        - Sleeps on condition variable    │
              │        - Wakes at precise ms deadlines   │
              │                                          │
              │        model->updateRunningEffects()     │
              │              ↓                           │
              │        RunningEffect::update()           │
              └──────────────────────────────────────────┘
                           │
                           ▼
              ┌──────────────────────────────────────────┐
              │        Return Values                     │
              │                                          │
              │        > 0   → Reschedule in N ms        │
              │        0     → EFFECT_DONE (delete)      │
              │        -1    → EFFECT_AFTER_NEXT_OUTPUT  │
              └──────────────────────────────────────────┘
                           │
                           ▼
              ┌──────────────────────────────────────────┐
              │        doOverlays() Phases               │
              │                                          │
              │  Phase 1: Flush externally-dirtied       │
              │         overlay buffers                  │
              │                                          │
              │  Phase 2: Apply sub-models (children)    │
              │                                          │
              │  Phase 3: Apply non-sub models           │
              │         Enabled(1) = opaque              │
              │         Transparent(2) = non-zero only   │
              │         TransparentRGB(3) = RGB non-zero │
              │                                          │
              │  Phase 4: Apply activeRanges             │
              │                                          │
              │  Phase 5: Process AFTER_NEXT_OUTPUT      │
              └──────────────────────────────────────────┘
```

## Plugin Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PluginManager                                      │
│                                                                             │
│  mPlugins:                mPlaylistPlugins:                            │
│  - Generic plugins        - eventCallback()                            │
│                           - mediaCallback()                            │
│                           - playlistCallback()                         │
│                           - playlistInserted()                         │
│                                                                             │
│  mChannelOutputPlugins:   mChannelDataPlugins:                         │
│  - createChannelOutput()  - modifySequenceData()                       │
│                           - modifyChannelData()                          │
│                                                                             │
│  mAPIProviderPlugins:     mShlibHandles:                               │
│  - registerApis()         - Plugin shared library handles              │
│  - unregisterApis()                                      │
│  - addControlCallbacks()                               │
└─────────────────────────────────────────────────────────────────────┘
```

## Channel Output Plugin Hierarchy

```
┌─────────────────────────────────────────────────────────────────────┐
│                    ChannelOutput                                      │
│                                                                             │
│  virtual void Init(int startChannel, int channelCount) = 0;            │
│  virtual void SendData(const uint8_t* data) = 0;                       │
│  virtual void PrepData(uint8_t* data) = 0;                             │
│  virtual std::vector<std::pair<int, int>> GetRequiredChannelRanges()  │
│      = 0;                                                              │
│                                                                             │
└──────────────────────────────────┬────────────────────────────────────┘
                                   │
                                   │ inherits from
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│               ThreadedChannelOutput (optional)                        │
│                                                                             │
│  uint8_t* writeBuffer;     // Double-buffer for async send             │
│  uint8_t* sendBuffer;       │
│  std::thread sendThread;    │
│  std::mutex sendMutex;        │
│  std::condition_variable   │
│      sendCv;                    │
│  void SendLoop();              │
│                                                                             │
└──────────────────────────────────┬────────────────────────────────────┘
                                   │
                                   │ concrete implementations
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│               Channel Output Plugins (41+)                            │
│                                                                             │
│  UDP/Ethernet:   E131.cpp, ArtNet.cpp, KiNet.cpp, DDP.cpp,          │
│                  GenericUDPOutput.cpp, UDMX.cpp                        │
│                                                                             │
│  GPIO/Direct:    BBB48String.cpp, GPIO.cpp, GPIO595.cpp,            │
│                  rpi_ws281x.cpp, RGBMatrix.cpp, SPIws2801.cpp,      │
│                  MCP23017.cpp, PCA9685.cpp, PCF8574.cpp,             │
│                  MAX7219Matrix.cpp                                   │
│                                                                             │
│  Serial:         BBBSerial.cpp, GenericSerial.cpp, SerialChannelOutput│
│                                                                             │
│  Special:        MQTTOutput.cpp, VirtualDisplay.cpp,                │
│                  HTTPVirtualDisplay.cpp, ModelPixelStrings.cpp,      │
│                  ControlChannelOutput.cpp                              │
└─────────────────────────────────────────────────────────────────────┘
```

## Output Processor Chain

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PrepareChannelData()                               │
│                                                                             │
│  For each output processor in order:                                   │
│      for (auto& p : outputProcessors.processors) {                     │
│          for (int i = 0; i < channelCount; i++) {                       │
│              data[i] = p->process(data[i]);                             │
│          }                                                             │
│      }                                                                 │
│                                                                             │
└──────────────────────────────────┬────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Processor Chain                                    │
│                                                                             │
│  1. RemapOutputProcessor           - Channel remapping                 │
│      [outputMap[channel] or 0]                                       │
│                                                                             │
│  2. SetValueOutputProcessor        - Set all channels to value         │
│      [value]                                                           │
│                                                                             │
│  3. BrightnessOutputProcessor      - Brightness + gamma correction     │
│      [value * brightness * gamma]                                      │
│                                                                             │
│  4. ColorOrderOutputProcessor      - RGB/BGR swap                      │
│      [swap channels]                                                     │
│                                                                             │
│  5. HoldValueOutputProcessor       - Hold last value                   │
│      [lastValue[channel] or value]                                       │
│                                                                             │
│  6. ThreeToFourOutputProcessor     - R → RGB expansion                 │
│      [if channel%3==0: red=value; elif channel%3==1: green=value;      │
│       else: blue=value; return red]                                      │
│                                                                             │
│  7. OverrideZeroOutputProcessor    - Override zero channels            │
│      [overrideValue or value]                                            │
│                                                                             │
│  8. FoldOutputProcessor            - Fold channel ranges              │
│      [fold(value, width, height)]                                        │
│                                                                             │
│  9. ClampValueOutputProcessor      - Clamp to range                     │
│      [min(max(value, min), max)]                                         │
│                                                                             │
│ 10. ScaleValueOutputProcessor      - Scale values                       │
│      [value * scale / 255]                                               │
│                                                                             │
└──────────────────────────────────┬────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Each Output's PrepData()                           │
│                                                                             │
│  After all processors, each channel output can do final transforms:    │
│      output->PrepData(data)                                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────┘
```

## Main Event Loop

```
┌─────────────────────────────────────────────────────────────────────┐
│                    MainLoop()                                         │
│                                                                             │
│  while (runMainFPPDLoop) {                                               │
│                                                                             │
│  1. Initialize subsystems (once):                                        │
│      - Command socket initialization                                     │
│      - MultiSync control socket                                          │
│      - Bridge initialization                                             │
│      - API server                                                        │
│      - OutputMonitor, GPIOManager, PluginManager                         │
│      - NetworkMonitor, Sensors, FileMonitor, MDNSManager                │
│                                                                             │
│  2. Register callbacks with EPollManager                                 │
│      std::map<int, std::function<bool(int)>> callbacks;                  │
│      for each FD: EPollManager::addFileDescriptor(FD, callback)          │
│                                                                             │
│  3. Wait for events                                                      │
│      EPollManager::waitForEvents(sleepms)                                  │
│      - 10ms when playing                                                 │
│      - 50ms when idle                                                     │
│                                                                             │
│  4. Handle events                                                        │
│      if (epollresult == EPollManager::SOME_TRUE) {                        │
│          pushBridgeData();                                               │
│      }                                                                   │
│                                                                             │
│  5. Process Player state machine                                         │
│      if (Player::INSTANCE.IsPlaying()) {                                  │
│          Player::INSTANCE.Process();                                      │
│      }                                                                   │
│                                                                             │
│  6. Check scheduler                                                        │
│      scheduler->CheckIfShouldBePlayingNow();                             │
│                                                                             │
│  7. Force channel output if needed                                       │
│      forceChannelOutput();                                               │
│                                                                             │
│  8. Periodic ping every 1 second (20 cycles × 50ms)                      │
│      multiSync->PeriodicPing();                                          │
│                                                                             │
│  9. Fire timers                                                            │
│      EPollManager::fireTimers();                                         │
│                                                                             │
│  10. Process curl requests                                               │
│       curlManager->processPendingRequests();                              │
│                                                                             │
│  }                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

## Threading Model

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Main Thread                                        │
│  - Event loop (EPoll/kqueue)                                        │
│  - Subsystem coordination                                            │
│  - Signal handling                                                   │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              │ coordinates
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Channel Output Thread                              │
│  - ReadSequenceData()                                                │
│  - ProcessSequenceData()                                             │
│  - SendSequenceData()                                                │
│  - Background processing (50ms idle, 10ms playing)                   │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              │ triggers
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Overlay Effect Thread                              │
│  - doOverlayModelEffects()                                           │
│  - RunningEffect::update()                                           │
│  - Precise ms timing                                                 │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    WarningHolder Notify Thread                        │
│  - Warning notifications                                             │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    PublishStats Thread (detached)                     │
│  - Periodic stats upload (every 10 days)                             │
│  - Standalone, no coordination                                       │
└─────────────────────────────────────────────────────────────────────┘
```

## Synchronization Model

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Primary Locks                                      │
│                                                                             │
│  m_sequenceLock (recursive_mutex)                                       │
│  - Protects FSEQ file operations                                       │
│  - Protects bridge data access                                         │
│  - Location: Sequence.h:108                                            │
│                                                                             │
│  frameCacheLock (mutex)                                                 │
│  - Protects frame cache                                                │
│  - Between read and output threads                                     │
│  - Location: Sequence.h:118                                            │
│                                                                             │
│  m_bridgeRangesLock (mutex)                                             │
│  - Protects bridge data ranges                                         │
│  - Protects expiry timestamps                                          │
│  - Location: Sequence.h:91                                             │
│                                                                             │
│  outputProcessors.processorsLock (mutex)                                │
│  - Protects processor list during execution                            │
│  - Location: ChannelOutputSetup.h:74                                   │
│                                                                             │
│  activeModelsLock (recursive_mutex)                                     │
│  - Protects active overlay model list                                  │
│  - During doOverlays phases 1-4                                        │
│  - Location: PixelOverlay.h                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────┘
```

## Channel Output Setup Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│              InitializeChannelOutputs()                               │
│                                                                             │
│  1. Load channeloutputs.json                                           │
│      config/channeloutputs.json                                        │
│                                                                             │
│  2. For each output:                                                   │
│      std::string soFile = "libfpp-co-" + type + ".so";                 │
│      void* handle = dlopen(soFile, RTLD_LAZY);                          │
│      createChannelOutput_fn func = (createChannelOutput_fn)dlsym(h,    │
│          "createChannelOutput");                                       │
│      ChannelOutput* output = func();                                    │
│                                                                             │
│  3. Create linked list of outputs                                      │
│      FPPChannelOutputInstance* inst = new FPPChannelOutputInstance();  │
│      inst->startChannel = startChannel;                                  │
│      inst->channelCount = channelCount;                                  │
│      inst->output = output;                                             │
│      addChannelOutput(inst);                                            │
│                                                                             │
│  4. Compute output ranges                                              │
│      output->GetRequiredChannelRanges()                                 │
│      - Collect ranges                                                    │
│      - Sort and combine overlapping ranges                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────┘
```

## Error Handling Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Crash Handler                                      │
│                                                                             │
│  Signals: SIGFPE, SIGILL, SIGBUS, SIGSEGV, SIGABRT                     │
│                                                                             │
│  1. Log crash info                                                       │
│      LogErr("Crash handler called in thread %u")                        │
│      if (!sequence->m_seqFilename.empty()) {                            │
│          LogErr("   while playing %s at %d ms")                         │
│      }                                                                   │
│                                                                             │
│  2. Attempt backtrace                                                    │
│      if (dumpstack_gdb()) {                                              │
│          // Try gdb if debugger present                                  │
│      } else {                                                            │
│          backtrace() and write to /tmp/fppd_crash.log                   │
│      }                                                                   │
│                                                                             │
│  3. Upload crash report                                                  │
│      if (ShareCrashData >= 1) {                                          │
│          Upload to http://dankulp.com/crashUpload                        │
│          Keep max 10 crash reports                                       │
│      }                                                                   │
│                                                                             │
│  4. Cleanup and exit                                                       │
│      inCrashHandler = false;                                             │
│      runMainFPPDLoop = 0;                                                │
│      if (s != SIGQUIT && s != SIGUSR1) {                                 │
│          WarningHolder::AddWarning("FPPD has crashed")                   │
│          exit(-1)                                                        │
│      }                                                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────┘
```

## Initialization Sequence

```
┌─────────────────────────────────────────────────────────────────────┐
│                    main()                                             │
│                                                                             │
│  1. setupExceptionHandlers()                                             │
│                                                                             │
│  2. FPPLogger::Init()                                                      │
│                                                                             │
│  3. checkASan()                                                            │
│                                                                             │
│  4. LoadSettings()                                                         │
│      Load key=value settings from /media/settings                          │
│                                                                             │
│  5. curl_global_init()                                                     │
│                                                                             │
│  6. Magick::InitializeMagick()                                             │
│                                                                             │
│  7. parseArguments()                                                       │
│                                                                             │
│  8. Check for restarted flag                                               │
│                                                                             │
│  9. Log version info if logging to file                                    │
│                                                                             │
│ 10. Settings FileMonitor                                                   │
│                                                                             │
│ 11. CreateDaemon()  [if configured]                                        │
│      fork(), setsid()                                                      │
│                                                                             │
│ 12. GPIO::Init()                                                           │
│                                                                             │
│ 13. srandom(time(NULL))                                                    │
│                                                                             │
│ 14. CommandManager::Init()                                                 │
│                                                                             │
│ 15. MQTT::init()                                                           │
│      - Connect to broker                                                   │
│      - Register callbacks                                                  │
│                                                                             │
│ 16. WarningHolder::StartNotifyThread()                                     │
│                                                                             │
│ 17. Boot delay check                                                       │
│                                                                             │
│ 18. new Scheduler()                                                        │
│                                                                             │
│ 19. new Playlist()                                                         │
│                                                                             │
│ 20. new Sequence()                                                         │
│                                                                             │
│ 21. MultiSync::Init()                                                      │
│                                                                             │
│ 22. Sensors::DetectHWSensors()                                             │
│                                                                             │
│ 23. Cape::Init()                                                           │
│                                                                             │
│ 24. Player::INSTANCE.Init()                                                │
│                                                                             │
│ 25. PluginManager::INSTANCE.init()                                         │
│                                                                             │
│ 26. InitializeMediaOutput()                                                │
│                                                                             │
│ 27. PixelOverlayManager::INSTANCE.Initialize()                             │
│                                                                             │
│ 28. PingManager::INSTANCE.Initialize()                                     │
│                                                                             │
│ 29. InitializeChannelOutputs()                                             │
│                                                                             │
│ 30. PluginManager::INSTANCE.loadUserPlugins()                              │
│                                                                             │
│ 31. Effects initialization                                                 │
│                                                                             │
│ 32. ChannelTester and Locale commands                                      │
│                                                                             │
│ 33. multiSync->WriteRuntimeInfoFile()                                      │
│                                                                             │
│ 34. MainLoop()                                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Web UI Layer Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Web UI Layer (www/)                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│   Technology Stack:                                                           │
│   - PHP 7.x with Limonade micro-framework (v0.5.0)                           │
│   - Bootstrap 3.x for UI                                                      │
│   - jQuery for DOM manipulation                                               │
│   - jQuery TableSorter for tables                                             │
│                                                                               │
│   Directory Structure:                                                        │
│   www/                                                                          │
│     api/                                                                        │
│       controllers/     (25 REST-like controllers)                            │
│       lib/             (Limonade framework, custom libs)                     │
│     common/            (Shared PHP utilities)                                │
│     help/              (Help pages)                                          │
│     images/            (Static assets)                                       │
│     jquery/            (jQuery plugins)                                      │
│     media/             (Dynamic content)                                     │
│                                                                               │
│   API Controllers:                                                            │
│   ┌──────────────┬──────────────┬──────────────┬──────────────┐            │
│   │ backups.php  │ cape.php     │ channel.php  │ configfile.php│            │
│   │ email.php    │ effects.php  │ events.php   │ files.php     │            │
│   │ git.php      │ help.php     │ media.php    │ network.php   │            │
│   │ options.php  │ playlist.php │ plugin.php   │ proxies.php   │            │
│   │ schedule.php │ scripts.php  │ sequence.php │ settings.php  │            │
│   │ stats.php    │ system.php   │ testmode.php │               │            │
│   └──────────────┴──────────────┴──────────────┴──────────────┘            │
│                                                                               │
│   Key Files:                                                                  │
│   - www/config.php      - Configuration, media directory, settings          │
│   - www/common.php      - Shared utilities (ScrubFile, ReadSettingFromFile) │
│   - www/index.php       - Main dashboard page                               │
│                                                                               │
│   Settings System:                                                            │
│   - Key-value store in /media/settings                                      │
│   - Loaded at runtime into $settings array                                  │
│   - Helper: GetSettingValue($name, $default, $prefix, $suffix)              │
│                                                                               │
│   API Pattern:                                                                │
│   - Function names match HTTP endpoints (e.g., sequence_GetInfo())         │
│   - Return arrays as JSON responses                                         │
│   - Integrated with CommandManager                                          │
│                                                                               │
│   UI Pages:                                                                   │
│   - Dashboard (playlist, player controls, sync stats)                       │
│   - Settings pages (input, output, playback, system, email, logs)          │
│   - Configuration editors (channel outputs, models, presets)               │
│   - File browser, script browser, help system                               │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

*Generated: 2026-04-01*

