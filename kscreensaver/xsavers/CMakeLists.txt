qt2_wrap_cpp(base_MOC SOURCES saver.h demowin.h)
add_library(kxsavers_base STATIC  xlock.cpp main.cpp demowin.cpp saver.cpp helpers.cpp ${base_MOC})
target_link_libraries(kxsavers_base kde2::kdeui)
get_target_property(KSS_INCLUDE_PATH kde2::kscreensaver INTERFACE_INCLUDE_DIRECTORIES)
target_include_directories(kxsavers_base PUBLIC ${KSS_INCLUDE_PATH})

qt2_wrap_cpp(kswarm_MOC SOURCES swarm.h)
add_executable(kswarm.kss swarm.cpp ${kswarm_MOC})
target_link_libraries(kswarm.kss kxsavers_base)

qt2_wrap_cpp(krock_MOC SOURCES rock.h)
add_executable(krock.kss rock.cpp ${krock_MOC})
target_link_libraries(krock.kss kxsavers_base)

qt2_wrap_cpp(kslidescreen_MOC SOURCES slidescreen.h)
add_executable(kslidescreen.kss slidescreen.cpp xs_colors.c xs_hsv.c xs_visual.c ${kslidescreen_MOC})
target_link_libraries(kslidescreen.kss kxsavers_base)

qt2_wrap_cpp(kpyro_MOC SOURCES pyro.h)
add_executable(kpyro.kss pyro.cpp ${kpyro_MOC})
target_link_libraries(kpyro.kss kxsavers_base)

qt2_wrap_cpp(kbouboule_MOC SOURCES bouboule.h)
add_executable(kbouboule.kss bouboule.cpp ${kbouboule_MOC})
target_link_libraries(kbouboule.kss kxsavers_base Qt::Qt2)

install(FILES
        KPyro.desktop
        KBouboule.desktop
        KRock.desktop
        KSlidescreen.desktop
        KSwarm.desktop
    DESTINATION "${KDE2_APPSDIR}/System/ScreenSavers"
)

install(TARGETS
    kswarm.kss
    krock.kss
    kslidescreen.kss
    kpyro.kss
    kbouboule.kss
)

if (OPENGL_FOUND)
    qt2_wrap_cpp(kmorph3d_MOC SOURCES morph3d.h)
    add_executable(kmorph3d.kss morph3d.cpp ${kmorph3d_MOC})
    target_link_libraries(kmorph3d.kss kxsavers_base OpenGL::GL)

    qt2_wrap_cpp(kpipes_MOC SOURCES pipes.h)
    add_executable(kpipes.kss pipes.cpp ${kpipes_MOC})
    target_link_libraries(kpipes.kss kxsavers_base OpenGL::GL OpenGL::GLU)

    qt2_wrap_cpp(kspace_MOC SOURCES space.h)
    add_executable(kspace.kss space.cpp ${kspace_MOC})
    target_link_libraries(kspace.kss kxsavers_base OpenGL::GL OpenGL::GLU)

    install(TARGETS
        kmorph3d.kss
        kpipes.kss
        kspace.kss
    )

    install(FILES
        KMorph3D.desktop
        KPipes.desktop
        KSpace.desktop
        DESTINATION "${KDE2_APPSDIR}/System/ScreenSavers"
    )
endif(OPENGL_FOUND)
