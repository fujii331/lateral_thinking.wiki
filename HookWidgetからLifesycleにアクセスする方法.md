```
import 'package:flutter/material.dart';
import 'package:flutter_hooks/flutter_hooks.dart';
import 'package:hooks_riverpod/hooks_riverpod.dart';
import 'package:google_mobile_ads/google_mobile_ads.dart';
import 'package:audioplayers/audio_cache.dart';
import 'package:audioplayers/audioplayers.dart';

import './screens/title.screen.dart';
import './screens/lecture_tab.screen.dart';
import './screens/quiz_list.screen.dart';
import './screens/quiz_detail_tab.screen.dart';
import './providers/quiz.provider.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  MobileAds.instance.initialize();

  runApp(
    ProviderScope(
      child: MyApp(),
    ),
  );
}

useWidgetLifecycleObserver(
    BuildContext context, AudioPlayer bgm, AudioCache soundEffect) {
  return use(_WidgetObserver(bgm, soundEffect));
}

class _WidgetObserver extends Hook<void> {
  AudioPlayer bgm;
  final AudioCache soundEffect;

  _WidgetObserver(
    this.bgm,
    this.soundEffect,
  );

  // const _WidgetObserver();
  @override
  HookState<void, Hook<void>> createState() {
    return _WidgetObserverState(bgm, soundEffect);
  }
}

class _WidgetObserverState extends HookState<void, _WidgetObserver>
    with WidgetsBindingObserver {
  AudioPlayer bgm;
  final AudioCache soundEffect;

  _WidgetObserverState(
    this.bgm,
    this.soundEffect,
  );

  @override
  void build(BuildContext context) {}

  @override
  void initHook() {
    super.initHook();
    soundEffect.loadAll([
      'sounds/correct_answer.mp3',
      'sounds/tap.mp3',
      'sounds/cancel.mp3',
      'sounds/quiz_button.mp3',
      'sounds/hint.mp3',
    ]);
    Future(() async {
      bgm = await soundEffect.loop('sounds/bgm.mp3',
          volume: 0.2, isNotification: true);
    });
    WidgetsBinding.instance!.addObserver(this);
  }

  @override
  void dispose() {
    WidgetsBinding.instance!.removeObserver(this);
    super.dispose();
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state == AppLifecycleState.paused) {
      print('出て行った');
      bgm.pause();
    } else if (state == AppLifecycleState.resumed) {
      print('戻ってきた');
      bgm.resume();
    } else if (state == AppLifecycleState.inactive) {
      print('広告');
      bgm.pause();
    }
    print('どうなってる？？');
    print(state);
    super.didChangeAppLifecycleState(state);
  }
}

class MyApp extends HookWidget {
  Future initSoundAction(BuildContext context) async {
    final AudioCache soundEffect = useProvider(soundEffectProvider).state;
    soundEffect.loadAll([
      'sounds/correct_answer.mp3',
      'sounds/tap.mp3',
      'sounds/cancel.mp3',
      'sounds/quiz_button.mp3',
      'sounds/hint.mp3',
    ]);
    context.read(bgmProvider).state = await soundEffect.loop('sounds/bgm.mp3',
        volume: 0.2, isNotification: true);

    context.read(initBgmProvider).state = true;
  }

  @override
  Widget build(BuildContext context) {
    final bool bgmFlg = useProvider(initBgmProvider).state;
    final AudioCache soundEffect = useProvider(soundEffectProvider).state;
    // final AudioPlayer bgm = useProvider(bgmProvider).state;
    useWidgetLifecycleObserver(
        context, context.read(bgmProvider).state, soundEffect);

    // if (!bgmFlg) {
    //   initSoundAction(context);
    // }

    return MaterialApp(
      title: 'LateralThinking',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        canvasColor: Colors.grey.shade100,
        fontFamily: 'KiwiMaru',
        pageTransitionsTheme: const PageTransitionsTheme(
          builders: <TargetPlatform, PageTransitionsBuilder>{
            TargetPlatform.android: CupertinoPageTransitionsBuilder(),
            TargetPlatform.iOS: CupertinoPageTransitionsBuilder(),
          },
        ),
        textTheme: ThemeData.light().textTheme.copyWith(
              bodyText1: TextStyle(
                fontSize: 17.0,
                color: Colors.black,
                fontFamily: 'NotoSerifJP',
              ),
              bodyText2: TextStyle(
                fontSize: 15.5,
                color: Colors.black,
                fontFamily: 'NotoSerifJP',
              ),
              button: TextStyle(
                fontSize: 20.0,
              ),
              headline1: TextStyle(
                fontSize: 18.0,
                color: Colors.white,
                fontFamily: 'NotoSerifJP',
              ),
              headline2: TextStyle(
                // 質問済みリスト用 黒
                fontSize: 18.0,
                color: Colors.black,
                fontFamily: 'NotoSerifJP',
              ),
              headline3: TextStyle(
                // 質問済みリスト用 黒 小さめ
                fontSize: 16.0,
                color: Colors.black,
                fontFamily: 'NotoSerifJP',
              ),
            ),
      ),
      initialRoute: '/',
      routes: <String, WidgetBuilder>{
        '/': (BuildContext context) => TitleScreen(),
        LectureTabScreen.routeName: (BuildContext context) =>
            LectureTabScreen(),
        QuizListScreen.routeName: (BuildContext context) => QuizListScreen(),
        QuizDetailTabScreen.routeName: (BuildContext context) =>
            QuizDetailTabScreen(),
      },
      onUnknownRoute: (settings) {
        return MaterialPageRoute(
          builder: (ctx) => TitleScreen(),
        );
      },
    );
  }
}
```