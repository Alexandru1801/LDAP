Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  config.vm.define "dns" do |dns|
    dns.vm.hostname = "dns.alexandru.test"
    dns.vm.network "private_network", ip: "192.168.57.5"
  end

  config.vm.define "negocio" do |negocio|
    negocio.vm.hostname = "negocio.alexandru.test"
    negocio.vm.network "private_network", ip: "192.168.57.7"
  end

  config.vm.define "ldap" do |ldap|
    ldap.vm.hostname = "ldap.alexandru.test"
    ldap.vm.network "private_network", ip: "192.168.57.8"
  end
end
