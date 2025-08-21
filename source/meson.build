core_srcs = files(
  'core/commandline.cpp',
  'core/commands/assign.cpp',
  'core/commands/clear.cpp',
  'core/commands/load.cpp',
  'core/commands/move.cpp',
  'core/commands/print.cpp',
  'core/commands/save.cpp',
  'core/commands/set.cpp',
  'core/config_parse.cpp',
  'core/devices/device_manager.cpp',
  'core/devices/generic/generic_device.cpp',
  'core/devices/generic/generic_file.cpp',
  'core/devices/generic/generic_manager.cpp',
  'core/devices/generic/generic_parse.cpp',
  'core/devices/input_source.cpp',
  'core/event_translators/axis/axis2axis.cpp',
  'core/event_translators/axis/axis2btns.cpp',
  'core/event_translators/axis/axis2rel.cpp',
  'core/event_translators/button/btn2axis.cpp',
  'core/event_translators/button/btn2btn.cpp',
  'core/event_translators/button/btn2rel.cpp',
  'core/event_translators/general/multitrans.cpp',
  'core/event_translators/general/redirect_trans.cpp',
  'core/event_translators/group/calibratable.cpp',
  'core/event_translators/group/exclusive_chord.cpp',
  'core/event_translators/group/simple_chord.cpp',
  'core/event_translators/group/stick_dpad.cpp',
  'core/event_translators/group/thumbstick.cpp',
  'core/event_translators/group/wiigyromouse.cpp',
  'core/eventlists/eventlist.cpp',
  'core/eventlists/gamepad_event_list.cpp',
  'core/moltengamepad.cpp',
  'core/options.cpp',
  'core/output_slot.cpp',
  'core/parser.cpp',
  'core/plugin_loader.cpp',
  'core/profile.cpp',
  'core/protocols/debug_messages.cpp',
  'core/protocols/message_stream.cpp',
  'core/protocols/ostream_protocol.cpp',
  'core/protocols/socket/socket_in.cpp',
  'core/protocols/socket/socket_out.cpp',
  'core/slot_manager.cpp',
  'core/virtual_devices/virtual_device.cpp',
  'core/virtual_devices/virtual_gamepad.cpp',
  'core/virtual_devices/virtual_kbm.cpp',
  'core/main.cpp',
  'core/udev.cpp',
  'core/uinput.cpp',
)

known_plugins = [
  'example',
  'joycon',
  'steamcontroller',
  'wiimote',
]

plugin_deps = {
  'example': [],
  'joycon': [],
  'steamcontroller': ['scraw', 'scrawpp'],
  'wiimote': [],
}

plugin_sources = {
  'example': files(
    'plugin/example/example_device.cpp',
    'plugin/example/example_manager.cpp',
    'plugin/example/plugin_api.cpp',
  ),

  'joycon': files(
    'plugin/joycon/joycon.cpp',
    'plugin/joycon/joycon_manager.cpp',
    'plugin/joycon/joycon_plugin.cpp',
  ),

  'steamcontroller': files(
    'plugin/steamcontroller/sc_plugin.cpp',
    'plugin/steamcontroller/steam_controller_manager.cpp',
    'plugin/steamcontroller/steam_controller.cpp',
  ),

  'wiimote': files(
    'plugin/wiimote/wii_default_profile.cpp',
    'plugin/wiimote/wii_events.cpp',
    'plugin/wiimote/wii_plugin.cpp',
    'plugin/wiimote/wiimote.cpp',
    'plugin/wiimote/wiimote_manager.cpp',
  ),
}
