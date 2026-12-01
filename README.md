# Android-Permission-monitoring-and-restriction-changes
cat > README.md <<'EOF'
# AppGuard — 基于 Android Framework 的应用启动管控系统

基于 AOSP 10.0.0_r47，实现对指定包名应用的启动拦截与名单管理。

## 改动文件
- frameworks/base/.../ActivityStarter.java — 启动拦截点
- frameworks/base/.../AppGuardService.java — 名单服务（Binder）
- frameworks/base/.../ActivityTaskManagerService.java — 查询转发
- frameworks/base/.../SystemServer.java — 服务注册
- frameworks/base/.../AndroidManifest.xml — signature 权限
- frameworks/base/.../privapp-permissions-platform.xml — shell 授权
- system/sepolicy/... — 服务 SELinux 上下文
- packages/apps/AppGuardAdmin/ — 平台签名的管理端 App

## 编译
source build/envsetup.sh && lunch aosp_x86_64-eng
m -j4
mmm packages/apps/AppGuardAdmin

## 验证
adb shell cmd appguard add com.example.appguardtarget
adb shell monkey -p com.example.appguardtarget -c android.intent.category.LAUNCHER 1
EOF
