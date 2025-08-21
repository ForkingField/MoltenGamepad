ver_h = configure_file(
  input: 'version.h.in',
  output: 'version.h',
  configuration: {
    'SCRAW_VERSION_MAJOR': scr_version[0],
    'SCRAW_VERSION_MINOR': scr_version[1],
    'SCRAW_VERSION_PATCH': scr_version[2],
    'SCRAW_VERSION': meson.project_version()
  },
)
