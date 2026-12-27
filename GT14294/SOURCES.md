# 制作来源与使用范围

| 内容 | 制作方式与来源 |
| --- | --- |
| 模型与分件 | 本单独立设计，用原生网格、曲线、修改器和层级搭建。逐件名称、所属集合、用材和修改器见 evidence/detail.json 的 parts。 |
| 材质与纹理 | 自制节点和程序参数，不依赖外部图片、下载纹理或付费素材。 |
| 控制与反馈 | 自定义属性、局部坐标及简单表达式驱动。控制项和改参数据见 task.json。 |
| 布光、视图 | 在本工程中设置相机和光源，直接由 Blender Cycles 渲染。图像压缩像素块保留原样，未附工作站文件路径。 |
| 验证和说明 | 为原生工程编写的验证脚本和操作说明。测量过程在 Blender 中实际运行，程序执行摘要和可复算记录随包附上。 |

使用生成式 AI 辅助原创构思、参数设定、程序化制作、检查脚本和说明撰写。未使用外购模型、商标、真人资料、真实业务数据或第三方贴图。Blender 软件本身不随包分发。

允许本单委托方将以上本项目原创交付物用于内部评测、分析、改编造题、改写加工，以及 AI 模型训练与评测。允许为上述目的复制、修改和复现。此声明不涉及第三方软件的权利转让。

## 索引

本版的原生自制节点材质共 16 种，分别为 BlueEdge、Bronze、CableJacket、DeepBlue、Gunmetal、Indicator、InkBlue、Ivory、LightBoard、Machined、Opal、Recess、Rubber、SatinSteel、StudioGround、WarmEdge。

| 原创部件 | 所属集合 | 原生类型 | 用材 | 程序化构造 |
| --- | --- | --- | --- | --- |
| Ballast | Base | MESH | Gunmetal | BOOLEAN / BOOLEAN / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| BaseCowl | Base | MESH | InkBlue | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| BaseReveal | Base | MESH | Bronze | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| BaseSkirt | Base | MESH | DeepBlue | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| BezelScrew0 | Head | MESH | SatinSteel | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| BezelScrew1 | Head | MESH | SatinSteel | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| BezelScrew2 | Head | MESH | SatinSteel | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| BootRib0 | Cable | MESH | CableJacket | 基础几何 |
| BootRib1 | Cable | MESH | CableJacket | 基础几何 |
| BootRib2 | Cable | MESH | CableJacket | 基础几何 |
| CableBoot | Cable | MESH | Rubber | BEVEL / WEIGHTED_NORMAL |
| CableSocket | Cable | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| CoolingFin | Head | MESH | Gunmetal | ARRAY / BEVEL / WEIGHTED_NORMAL |
| CrownFastener0 | Head | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| CrownFastener1 | Head | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| CrownFastener2 | Head | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| CrownFastener3 | Head | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| CrownSeat | Head | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| CrownTrim | Head | MESH | SatinSteel | 基础几何 |
| Deck | Base | MESH | InkBlue | BEVEL / WEIGHTED_NORMAL |
| DeckSeam | Base | MESH | DeepBlue | 基础几何 |
| DeckSupport | Base | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| DialBezel | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| DialFace | Base | MESH | InkBlue | BEVEL / WEIGHTED_NORMAL |
| DialFaceRing | Base | MESH | Machined | 基础几何 |
| DialGrip0 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip1 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip10 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip11 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip12 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip13 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip14 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip15 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip16 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip17 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip18 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip19 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip2 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip20 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip21 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip22 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip23 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip24 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip25 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip26 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip27 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip28 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip29 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip3 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip30 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip31 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip32 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip33 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip34 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip35 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip4 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip5 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip6 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip7 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip8 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialGrip9 | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| DialIndex | Base | MESH | WarmEdge | BEVEL / WEIGHTED_NORMAL |
| DialSocket | Base | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| DialTick0 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| DialTick1 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| DialTick2 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| DialTick3 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| DialTick4 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| DialTick5 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| DialTick6 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| DialTick7 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| DialTick8 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| Diffuser | Head | MESH | Opal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| DimmerBody | Base | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| ElbowCenterSpacer | Elbow | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| ElbowEnd0Boss | Elbow | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ElbowEnd0BossRing | Elbow | MESH | Bronze | 基础几何 |
| ElbowEnd0Cap | Elbow | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ElbowEnd0Face | Elbow | MESH | SatinSteel | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ElbowEnd0HexFloor | Elbow | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| ElbowEnd0TurnedLine | Elbow | MESH | Machined | 基础几何 |
| ElbowEnd0Washer | Elbow | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| ElbowEnd1Boss | Elbow | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ElbowEnd1BossRing | Elbow | MESH | Bronze | 基础几何 |
| ElbowEnd1Cap | Elbow | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ElbowEnd1Face | Elbow | MESH | SatinSteel | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ElbowEnd1HexFloor | Elbow | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| ElbowEnd1TurnedLine | Elbow | MESH | Machined | 基础几何 |
| ElbowEnd1Washer | Elbow | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| ElbowPin | Elbow | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| ElbowSpacer0 | Elbow | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| ElbowSpacer1 | Elbow | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| ElbowThrust0 | Elbow | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| ElbowThrust1 | Elbow | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| EmitterBoard | Head | MESH | LightBoard | BEVEL / WEIGHTED_NORMAL |
| EmitterCarrier | Head | MESH | Ivory | BEVEL / WEIGHTED_NORMAL |
| FlexCord | Cable | CURVE | CableJacket | HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK / HOOK |
| HeadBootRib0 | Cable | MESH | CableJacket | BEVEL / WEIGHTED_NORMAL |
| HeadBootRib1 | Cable | MESH | CableJacket | BEVEL / WEIGHTED_NORMAL |
| HeadBootRib2 | Cable | MESH | CableJacket | BEVEL / WEIGHTED_NORMAL |
| HeadCableGland | Cable | MESH | Rubber | BEVEL / WEIGHTED_NORMAL |
| HeadCableRing | Cable | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| HeadCableSaddle | Cable | MESH | Rubber | BOOLEAN / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| HeadCableSleeve | Cable | MESH | Rubber | BEVEL / WEIGHTED_NORMAL |
| HeadTongue | Head | MESH | InkBlue | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| HeatSpreader | Head | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| InputCenter | Base | MESH | Machined | BEVEL / WEIGHTED_NORMAL |
| InputContact | Base | MESH | Bronze | 基础几何 |
| InputGrommet | Base | MESH | Rubber | BEVEL / WEIGHTED_NORMAL |
| InputSeat | Base | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| InputWell | Base | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| LowerBridge0 | LowerArm | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| LowerBridge0Button0 | LowerArm | MESH | BlueEdge | BEVEL / WEIGHTED_NORMAL |
| LowerBridge0Button1 | LowerArm | MESH | BlueEdge | BEVEL / WEIGHTED_NORMAL |
| LowerBridge0ClipEdge | Cable | MESH | Gunmetal | 基础几何 |
| LowerBridge0Collar0 | LowerArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| LowerBridge0Collar1 | LowerArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| LowerBridge0Stud0 | LowerArm | MESH | Machined | BEVEL / WEIGHTED_NORMAL |
| LowerBridge0Stud1 | LowerArm | MESH | Machined | BEVEL / WEIGHTED_NORMAL |
| LowerBridge0WireClip | Cable | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| LowerBridge0WirePost | Cable | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| LowerBridge1 | LowerArm | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| LowerBridge1Button0 | LowerArm | MESH | BlueEdge | BEVEL / WEIGHTED_NORMAL |
| LowerBridge1Button1 | LowerArm | MESH | BlueEdge | BEVEL / WEIGHTED_NORMAL |
| LowerBridge1ClipEdge | Cable | MESH | Gunmetal | 基础几何 |
| LowerBridge1Collar0 | LowerArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| LowerBridge1Collar1 | LowerArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| LowerBridge1Stud0 | LowerArm | MESH | Machined | BEVEL / WEIGHTED_NORMAL |
| LowerBridge1Stud1 | LowerArm | MESH | Machined | BEVEL / WEIGHTED_NORMAL |
| LowerBridge1WireClip | Cable | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| LowerBridge1WirePost | Cable | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| LowerElbowBush0 | Elbow | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| LowerElbowBush1 | Elbow | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| LowerLeaf0 | LowerArm | MESH | InkBlue | BOOLEAN / BOOLEAN / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| LowerLeaf1 | LowerArm | MESH | InkBlue | BOOLEAN / BOOLEAN / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| NeckBand | Head | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| NeckBandSeat | Head | MESH | Rubber | BEVEL / WEIGHTED_NORMAL |
| NeckBarrel | Head | MESH | DeepBlue | BOOLEAN / BOOLEAN |
| NeckSaddle | Head | MESH | DeepBlue | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| NeckSeam | Head | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| NeckSeamSeat | Head | MESH | Rubber | BEVEL / WEIGHTED_NORMAL |
| NeckShoulderSeat | Head | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| OpticBezel | Head | MESH | Ivory | BOOLEAN / BOOLEAN / BOOLEAN / BOOLEAN / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| OpticSeal | Head | MESH | Rubber | 基础几何 |
| OpticTrim | Head | MESH | WarmEdge | 基础几何 |
| PlateBondRing | Base | MESH | Rubber | BEVEL / WEIGHTED_NORMAL |
| PowerDot | Base | MESH | Indicator | BEVEL / WEIGHTED_NORMAL |
| PowerDotSocket | Base | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| Reflector | Head | MESH | Ivory | SOLIDIFY / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ReflectorSeat | Head | MESH | Rubber | BEVEL / WEIGHTED_NORMAL |
| RimHighlight | Head | MESH | Bronze | 基础几何 |
| RolledRim | Head | MESH | DeepBlue | BOOLEAN |
| ShadeShell | Head | MESH | InkBlue | SOLIDIFY / BOOLEAN / BOOLEAN / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ShadeShoulderSeam | Head | MESH | BlueEdge | BOOLEAN / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ShoulderEnd0Boss | Base | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ShoulderEnd0BossRing | Base | MESH | Bronze | 基础几何 |
| ShoulderEnd0Cap | Base | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ShoulderEnd0Face | Base | MESH | SatinSteel | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ShoulderEnd0HexFloor | Base | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| ShoulderEnd0TurnedLine | Base | MESH | Machined | 基础几何 |
| ShoulderEnd0Washer | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| ShoulderEnd1Boss | Base | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ShoulderEnd1BossRing | Base | MESH | Bronze | 基础几何 |
| ShoulderEnd1Cap | Base | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ShoulderEnd1Face | Base | MESH | SatinSteel | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| ShoulderEnd1HexFloor | Base | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| ShoulderEnd1TurnedLine | Base | MESH | Machined | 基础几何 |
| ShoulderEnd1Washer | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| ShoulderFoot | Base | MESH | InkBlue | BEVEL / WEIGHTED_NORMAL |
| ShoulderFootTrim | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| ShoulderLeafBush0 | LowerArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| ShoulderLeafBush1 | LowerArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| ShoulderPin | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| ShoulderSleeve | Base | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| ShoulderThrust0 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| ShoulderThrust1 | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| ShoulderYoke | Base | MESH | InkBlue | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| TractionBondRing | Base | MESH | Rubber | BEVEL / WEIGHTED_NORMAL |
| TractionRing | Base | MESH | Rubber | BEVEL / WEIGHTED_NORMAL |
| TurntableBand | Base | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| TurntableBed | Base | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| TurntableLower | Base | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| TurntableScribe | Base | MESH | BlueEdge | 基础几何 |
| TurntableTop | Base | MESH | DeepBlue | BEVEL / WEIGHTED_NORMAL |
| UnderPlate | Base | MESH | DeepBlue | BEVEL / WEIGHTED_NORMAL |
| UpperBridge0 | UpperArm | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| UpperBridge0Button0 | UpperArm | MESH | BlueEdge | BEVEL / WEIGHTED_NORMAL |
| UpperBridge0Button1 | UpperArm | MESH | BlueEdge | BEVEL / WEIGHTED_NORMAL |
| UpperBridge0ClipEdge | Cable | MESH | Gunmetal | 基础几何 |
| UpperBridge0Collar0 | UpperArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| UpperBridge0Collar1 | UpperArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| UpperBridge0Stud0 | UpperArm | MESH | Machined | BEVEL / WEIGHTED_NORMAL |
| UpperBridge0Stud1 | UpperArm | MESH | Machined | BEVEL / WEIGHTED_NORMAL |
| UpperBridge0WireClip | Cable | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| UpperBridge0WirePost | Cable | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| UpperBridge1 | UpperArm | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| UpperBridge1Button0 | UpperArm | MESH | BlueEdge | BEVEL / WEIGHTED_NORMAL |
| UpperBridge1Button1 | UpperArm | MESH | BlueEdge | BEVEL / WEIGHTED_NORMAL |
| UpperBridge1ClipEdge | Cable | MESH | Gunmetal | 基础几何 |
| UpperBridge1Collar0 | UpperArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| UpperBridge1Collar1 | UpperArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| UpperBridge1Stud0 | UpperArm | MESH | Machined | BEVEL / WEIGHTED_NORMAL |
| UpperBridge1Stud1 | UpperArm | MESH | Machined | BEVEL / WEIGHTED_NORMAL |
| UpperBridge1WireClip | Cable | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| UpperBridge1WirePost | Cable | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| UpperElbowBush0 | Elbow | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| UpperElbowBush1 | Elbow | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| UpperLeaf0 | UpperArm | MESH | InkBlue | BOOLEAN / BOOLEAN / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| UpperLeaf1 | UpperArm | MESH | InkBlue | BOOLEAN / BOOLEAN / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| VentBaffle | Head | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| VentCrown | Head | MESH | DeepBlue | BOOLEAN / BOOLEAN / BOOLEAN / BOOLEAN / BOOLEAN / BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| WristEnd0Boss | Head | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| WristEnd0BossRing | Head | MESH | Bronze | 基础几何 |
| WristEnd0Cap | Head | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| WristEnd0Face | Head | MESH | SatinSteel | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| WristEnd0HexFloor | Head | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| WristEnd0TurnedLine | Head | MESH | Machined | 基础几何 |
| WristEnd0Washer | Head | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| WristEnd1Boss | Head | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| WristEnd1BossRing | Head | MESH | Bronze | 基础几何 |
| WristEnd1Cap | Head | MESH | Gunmetal | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| WristEnd1Face | Head | MESH | SatinSteel | BOOLEAN / BEVEL / WEIGHTED_NORMAL |
| WristEnd1HexFloor | Head | MESH | Recess | BEVEL / WEIGHTED_NORMAL |
| WristEnd1TurnedLine | Head | MESH | Machined | 基础几何 |
| WristEnd1Washer | Head | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| WristLeafBush0 | UpperArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| WristLeafBush1 | UpperArm | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| WristPin | Head | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| WristSleeve | Head | MESH | SatinSteel | BEVEL / WEIGHTED_NORMAL |
| WristThrust0 | Head | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| WristThrust1 | Head | MESH | Bronze | BEVEL / WEIGHTED_NORMAL |
| YokeFlute0 | Base | MESH | BlueEdge | BEVEL / WEIGHTED_NORMAL |
| YokeFlute1 | Base | MESH | BlueEdge | BEVEL / WEIGHTED_NORMAL |
| YokeStud0 | Base | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |
| YokeStud1 | Base | MESH | Gunmetal | BEVEL / WEIGHTED_NORMAL |

以上分件均由本项目独立程序化建模，使用生成式 AI 辅助结构与参数设计。未借用外部素材。
