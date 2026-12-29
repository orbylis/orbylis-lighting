unit = configuration_data()
unit.set('libexecdir', libexecdir)

configure_file(input: 'orbylis-lightingd.service.in', output: 'orbylis-lightingd.service', configuration: unit,
               install_dir: prefix / 'lib' / 'systemd' / 'system')
configure_file(input: 'orbylis-lighting-audio.service.in', output: 'orbylis-lighting-audio.service', configuration: unit,
               install_dir: prefix / 'lib' / 'systemd' / 'user')
install_data('org.orbylis.Lighting1.service', install_dir: datadir / 'dbus-1' / 'system-services')
install_data('org.orbylis.Lighting1.conf', install_dir: datadir / 'dbus-1' / 'system.d')
install_data('org.orbylis.lighting.policy', install_dir: datadir / 'polkit-1' / 'actions')
install_data('orbylis-lighting.sysusers', rename: 'orbylis-lighting.conf', install_dir: prefix / 'lib' / 'sysusers.d')
