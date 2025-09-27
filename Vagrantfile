# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Ubuntu 24.04 LTS (Noble Numbat) 박스 사용
  config.vm.box = "bento/ubuntu-24.04"
  
  # VM 설정
  config.vm.provider "virtualbox" do |vb|
    vb.name = "IaaS-WebServer"
    vb.memory = "2048"
    vb.cpus = 2
    vb.customize ["modifyvm", :id, "--groups", "/Vagrant-Labs"]
  end
  
  # 네트워크 설정 - 포트 포워딩 (게스트 80 -> 호스트 8080)
  config.vm.network "forwarded_port", guest: 80, host: 8080, auto_correct: true
  
  # 프라이빗 네트워크 설정 (옵션)
  config.vm.network "private_network", ip: "192.168.33.10"
  
  # 호스트명 설정
  config.vm.hostname = "iaas-webserver"
  
  # 프로비저닝 스크립트 실행
  config.vm.provision "shell", path: "bootstrap.sh"
  
  # 공유 폴더 설정
  config.vm.synced_folder ".", "/vagrant", type: "virtualbox"
end
