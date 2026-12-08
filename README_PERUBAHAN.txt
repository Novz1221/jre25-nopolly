Perubahan untuk repo jre25-nopolly (timpa file dengan path yang sama):

1. 7_removejdkdebuginfo.sh
   - debuginfo (*.debuginfo / *.diz) dikumpulkan dari seluruh folder build ke dizout/
   - JVMCI (jdk.internal.vm.ci) tidak lagi disertakan di jlink
   - modul tak terpakai dibuang: jdk.jdwp.agent, jdk.sctp, jdk.accessibility, jdk.naming.rmi
2. 8_tarjdk.sh
   - bin/keytool dan bin/rmiregistry dibuang dari JRE
3. patches/jre_25/android/ZZZZ_c1_guard_null_return_type.diff
   - patch HotSpot (c1_GraphBuilder.cpp, ciMethod.cpp): C1 melewati inlining method handle
     bila target atau return type bernilai null, alih-alih crash (SIGSEGV di try_method_handle_inline).
   - Sudah diuji bisa diterapkan (git apply) bersama patch Android lain pada tag jdk-25.0.5.0.2-ga.
     Belum dikompilasi (build penuh hanya bisa di GitHub Actions).
4. 5_clonejdk.sh
   - JDK 25 diperbarui dari jdk-25.0.5.0.2-ga ke jdk-25.0.5.1-ga (rilis GA terbaru saat ini).
   - Semua patch (Android + guard C1) sudah diuji bisa diterapkan pada tag ini.
   - Kode C1/ci tidak berubah antara kedua tag, jadi guard C1 tetap diperlukan.
5. patches/jre_25/android/ZZZZ_default_serial_gc.diff
   - HotSpot memilih Serial GC secara bawaan bila tidak ada GC yang dipilih lewat argumen.
   - Argumen eksplisit (-XX:+UseG1GC, -XX:+UseParallelGC, dst.) tetap menang.
   - Gunanya: bila argumen launcher rusak/tergabung, JVM tetap memakai Serial, bukan G1.
