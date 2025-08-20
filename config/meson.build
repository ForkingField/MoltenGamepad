subdirs = [
  ['gendevices', 'gendevices'],
  ['profiles', 'profiles'],
  ['profiles-auto', 'profiles/auto'],
]

foreach pair : subdirs
  install_subdir(
    pair[0],
    install_dir: join_paths(get_option('sysconfdir'), 'xdg', 'moltengamepad', pair[1]),
    install_tag: 'config_files',
    strip_directory: true,
  )
endforeach

install_data(
  'debian/40-gamepad-ownership.rules',
  rename: '40-moltengamepad-ownership.rules',
  install_dir: udev_dir,
  install_tag: 'sysuser',
)
