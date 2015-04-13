
Install from the source repo:

    wget http://vault.centos.org/7.1.1503/updates/Source/SPackages/kernel-3.10.0-229.1.2.el7.src.rpm 
    rpm -ivh kernel*.src.rpm 2>&1 | grep -v exist

Extracting the source:

    cd ~/rpmbuild/SPECS
    rpmbuild -bp --target=x86_64 kernel.spec

Install dependencies:

    sudo yum install -y rpm-build redhat-rpm-config asciidoc hmaccalc perl-ExtUtils-Embed pesign xmlto 
    sudo yum install -y audit-libs-devel binutils-devel elfutils-devel elfutils-libelf-devel
    sudo yum install -y  ncurses-devel newt-devel numactl-devel pciutils-devel python-devel zlib-devel


Building the kernel:
    rpmbuild -bb --target=`uname -m` kernel.spec 2> build-err.log | tee build-out.log

