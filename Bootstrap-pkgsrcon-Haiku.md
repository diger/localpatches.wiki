$ git clone https://github.com/NetBSD/pkgsrc.git

$ git clone https://github.com/diger/localpatches.git

$ cd pkgsrc/bootstrap

$ git apply ../localpatches/pkgsrc.patch

$ ./bootstrap --prefix /boot/pkgsrc-2024Q2 --prefer-pkgsrc yes --unprivileged

