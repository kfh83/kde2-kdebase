
kde2_module(kio_smbro SOURCES kio_smb.cpp my_process.cpp LIBS kde2::kio kde2::ksycoca kde2::kdesu)
install(FILES smb.protocol DESTINATION ${KDE2_SERVICESDIR})
install(FILES smb.html DESTINATION ${KDE2_DATADIR}/kioslave)
