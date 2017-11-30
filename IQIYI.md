E:\download>you-get --debug http://www.iqiyi.com/v_19rrelday8.html
[DEBUG] get_response: http://www.iqiyi.com/v_19rrelday8.html
[DEBUG] get_content: http://mixer.video.iqiyi.com/jp/mixin/videos/854356700
[DEBUG] get_content: http://www.iqiyi.com/v_19rrelday8.html
[DEBUG] get_content: http://cache.m.iqiyi.com/tmts/854356700/6bdab73ae0782bb3d2cdb90718ee8298/?t=1512024948060&sc=907941a50c007df81568b6c51af3bc41&src=76f90cbd92f94a2e925d83e8ccd22cb7
site:                爱奇艺 (Iqiyi)
title:               【飞碟说】第二季_20171130期
stream:
    - format:        TD
      container:     m3u8
      video-profile: 720p
      m3u8_url:      http://cache.m.iqiyi.com/mus/202689401/603b72b25329a2303a3c27d926ca8924/afbe8fd3d73448c9//20171129/9a/0f/46c83187d4960ce371fc86370eb43853.m3u8?qd_originate=tmts_py&tvid=854356700&bossStatus=0&qd_vip=0&px=&qd_src=3_31_312&prv=&previewType=&previewTime=&from=&qd_time=1512024947754&qd_p=8bd6fb1d&qd_asc=c8e8316d50ae5d7cbe7fa8c101bf6abc&qypid=854356700_04022000001000000000_4&qd_k=907941a50c007df81568b6c51af3bc41&isdol=0&code=2&qd_s=otv&vf=8d0f466dc42926f2969cdad0934cb5d2&np_tag=nginx_part_tag
    # download-with: you-get --format=TD [URL]

you-get: version 0.4.985, a tiny downloader that scrapes the web.
you-get: Namespace(URL=['http://www.iqiyi.com/v_19rrelday8.html'], cookies=None, debug=True, extractor_proxy=None, force=False, format=None, help=False, http_proxy=None, info=False, input_file=None, itag=None, json=False, no_caption=False, no_merge=False, no_proxy=False, output_dir='.', output_filename=None, password=None, player=None, playlist=False, socks_proxy=None, stream=None, timeout=600, url=False, version=False)
Traceback (most recent call last):
  File "<string>", line 11, in <module>
  File "src\you_get\__main__.py", line 92, in main
  File "src\you_get\common.py", line 1576, in main
  File "src\you_get\common.py", line 1465, in script_main
  File "src\you_get\common.py", line 1209, in download_main
  File "src\you_get\common.py", line 1567, in any_download
  File "src\you_get\extractor.py", line 59, in download_by_url
  File "src\you_get\extractors\iqiyi.py", line 209, in download
  File "src\you_get\common.py", line 1018, in download_url_ffmpeg
AssertionError: FFmpeg not installed.
you-get returned -1