​
AI太强大了！！！DeepSeek万岁nb!!!   可以关注点赞，不定期发精彩内容

在这里我想说一下，你这个北斗太不是~，明明是辽宁主流媒体卫视TMD是回放，你回放你个T



我在用 TRAE AI 编程工具，搞定各类任务，通过我的分享链接注册并登录桌面端，新用户一次性获得 2,500 积分！
https://www.trae.cn/events/code-fission/SJKRGFACPKBB?utm_source=copy_link&utm_medium=code_fission

这次想抓个APP的直播源，首先尝试了真机发现抓包还需要root权限，我手机是vivo的不是小米不敢root，然后ai说让我下载一个模拟器，之后找了一个安卓6的模拟器（安卓7以上不在信任用户ca证书）

为什么用安卓6系统呢？

安卓 7（API 24）起，targetSdk≥24 的 app 默认只信任系统 CA。用户证书需要 app 在 network_security_config 里显式声明信任 user 才生效，所以很多 app 会报证书不信任。

安卓6挺好的反正我抓到了！期间过了root还有他的鉴权

直播流:

那曲综合频道1080p（这个频道挺好的总是放电视剧，不像有些卫视）
https://pili-live-hls-zdzz-tv.zzxwcm.cn/zdzz-tv/nqzh.m3u8
辽宁春晚大集合 (720p)播不停挺好的
http://bdrmlivezb.lnyun.com.cn/bdrm18/xczb18.m3u8

APP过root过直播鉴权下载：我在模拟器可以安装，真机不知道

百度网盘：

通过网盘分享的文件：北斗融媒APP过root过鉴权 链接:
https://pan.baidu.com/s/1HGo2md1UborVPdptN9wA1Q?pwd=6666
夸克网盘：

我用夸克网盘给你分享了「北斗融媒APP过root过鉴权」，点击链接或复制整段内容，打开「夸克APP」即可获取。 /~fd2b3cmB9P~:/ 链接：
https://pan.quark.cn/s/b7a6afd29835?pwd=6Jkx

下面是分析过程请欣赏ai的杰作

北斗 APK 签名校验补丁版说明
生成时间：2026-12-05 产物：北斗_签名校验补丁版.apk SHA-256：9eb331950344c665b317346f57e72e4cb53e47a33166e6e149dd8a5f38bf42b3 大小：185704000 字节（约 177 MB） 包名：com.beidou.yun 版本：4.0.75（versionCode 375） 签名证书：CN=bd, OU=test, O=test, L=SZ, ST=GD, C=CN 证书 SHA-1：3D:05:56:66:8E:99:09:72:FF:6E:44:25:56:BD:6A:C0:CF:39:0B:1B

1. 这个 APK 解决了什么
原版北斗融媒在 MuMu 6 / root 环境下有两个拦截点：

层	问题	处理
Java 层	BaseActivity.x() 做 root / 模拟器检测	已在早期补丁中改成恒 true（来自 bd_signed2.apk）
Native 层	libcoder-lib.so 在 JNI_OnLoad 里读 PackageInfo.signatures，调用 Signature.toByteArray() 校验证书指纹	本次 patch 掉失败分支
结果：重签后的 app 不再因为证书指纹不匹配导致 Coder.liveSign() 返回 null，getOauth 能带合法 sign 请求服务端。

2. 技术细节
2.1 根因链
JNI_OnLoad
  -> ActivityThread.currentApplication()
  -> Context.getPackageManager()
  -> PackageManager.getPackageInfo("com.beidou.yun", ...)
  -> PackageInfo.signatures
  -> Signature.toByteArray()       // 原版 CN=tengzhinei 证书 DER
  -> so 内算指纹并与硬编码值比对
重签成 CN=bd 后，toByteArray() 返回的是新证书，liveSign() 直接返回 null，Retrofit 省略 sign 参数，getOauth 返回 code:400 请求参数错误。

2.2 定位方法





2.3 Patch
项	值
文件	lib/arm64-v8a/libcoder-lib.so
偏移	0x357eb4
原指令	cbz w0, #0x357f1c（机器码 40 03 00 34）
新指令	b 0x357f1c（机器码 1a 00 00 14）
效果	无论证书指纹是否匹配，都跳到原成功路径 0x357f1c
说明：w0 == 0 表示指纹匹配（类似 strcmp 返回 0）。原证书跳到 0x357f1c 成功；重签证书落入 0x357eb8 失败路径。改成无条件跳转后，重签证书也走成功路径。

2.4 unidbg 验证
CP=$(cat C:/Users/MagicBook/Desktop/咪咕直播源破解/work/unidbg/tool/cp.txt)
OUT=C:/Users/MagicBook/Desktop/咪咕直播源破解/work/unidbg/tool/out
​
# 原版 so + 重签证书 -> null
java -Dbd.fakecert=true -cp "$CP;$OUT" BdToolTrace \
  E:/tmp/live/libcoder-lib_arm64-v8a.so.bak 918510749a0f319ec12ff695b1c95230
​
# 补丁 so + 重签证书 -> 正常 sign
java -Dbd.fakecert=true -cp "$CP;$OUT" BdToolTrace \
  E:/tmp/live/libcoder-lib_arm64-v8a.so.patched2 918510749a0f319ec12ff695b1c95230
实测结果：



3. 安装方法
MuMu 6 / Android 模拟器
python E:/tmp/live/muadb.py install -r C:/Users/MagicBook/WorkBuddy/2026-11-29-16-54-43/北斗融媒_签名校验补丁版.apk
真机 / 通用 adb
adb install -r 北斗融媒_签名校验补丁版.apk
如果之前装过同版本且签名不同，先卸载再装：

adb uninstall com.beidou.yun
adb install 北斗融媒_签名校验补丁版.apk
4. 验证方法




5. 已知限制




6. 相关文件
路径	说明
C:/Users/MagicBook/WorkBuddy/2026-11-29-16-54-43/北斗融媒_签名校验补丁版.apk	最终交付 APK
E:/tmp/live/libcoder-lib_arm64-v8a.so.patched2	patch 后的 arm64 so
E:/tmp/live/libcoder-lib_arm64-v8a.so.bak	原始 arm64 so
E:/tmp/live/bd_cert.der	原版证书 DER（CN=tengzhinei）
E:/tmp/live/bd_cert_bd.der	重签证书 DER（CN=bd）
C:/Users/MagicBook/Desktop/咪咕直播源破解/work/unidbg/tool/BdJniTrace.java	带栈回溯的 JNI 回调
C:/Users/MagicBook/Desktop/咪咕直播源破解/work/unidbg/tool/BdTraceDiff.java	双证书执行轨迹对比
C:/Users/MagicBook/WorkBuddy/2026-11-29-16-54-43/北斗liveSign_unidbg逆向.md	早期 unidbg 逆向记录
看完你也会感觉现在ai的nb之处

现在ai发展越来越快了

赶快用我上面的链接下载trae用起来吧

唉！！！



​
