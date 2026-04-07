Vagrant.configure("2") do |config|

  # SERVIDOR
  config.vm.define "server" do |server|
    server.vm.box = "ubuntu/jammy64"
    server.vm.network "private_network", ip: "192.168.56.10"
    config.vm.network "public_network"
  end

  # CLIENTE
  config.vm.define "client" do |client|
    client.vm.box = "ubuntu/jammy64"
    client.vm.network "private_network", ip: "192.168.56.11"
  end

end