旷野纪行 V2.1 PWA Alpha
将本压缩包解压后的文件上传至 GitHub 仓库 main 分支根目录（包括隐藏的 .github 文件夹）。Settings > Pages > Source 选择 GitHub Actions，运行 Deploy game to Pages 工作流。部署成功后打开 Pages 提供的网址。iPhone Safari 分享 > 添加到主屏幕。首次联网加载并完成缓存后可尝试离线启动。iOS 不保证强制横屏，请手动旋转。60+ FPS 为目标，未进行真机实测。
本地测试：在此目录运行 python -m http.server 8000，电脑打开 http://localhost:8000。手机需 HTTPS 才能启用 service worker。