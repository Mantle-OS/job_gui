cmake_minimum_required(VERSION 3.25)

project(JosephsOddBuilder_Gui
    VERSION 0.1
    DESCRIPTION "Gui library for Joseph's Odd Builder"
    LANGUAGES CXX
)

set(JOBGUI_HEADERS

)

set(JOBGUI_SOURCES

)

set(JOBGUI_COLOR_HEADERS
    color/job_color_keywords.h
    color/job_color_string.h

    color/job_rgba.h # uint8_t
    color/job_rgba_16.h # uint16_t
    color/job_hsv.h
    color/job_hsl.h
    color/job_cmyk.h
    color/job_hwb.h
    color/job_ncol.h

    color/job_color_utils.h
    color/job_color.h
    color/job_color_codec.h
)

set(JOBGUI_COLOR_SOURCES

)

set(JOBGUI_TEXT_HEADERS

)

set(JOBGUI_TEXT_SOURCES

)

set(JOBGUI_CONTAINERS_HEADERS

)

set(JOBGUI_CONTAINERS_SOURCES

)

set(JOBGUI_LAYOUTS_HEADERS

)

set(JOBGUI_LAYOUTS_SOURCES

)

set(JOBGUI_ELEMENTS_HEADERS

)

set(JOBGUI_ELEMENTS_SOURCES

)

set(JOBGUI_COMPILE_THIS
    ${JOBGUI_HEADERS}               ${JOBGUI_SOURCES}
    ${JOBGUI_COLOR_HEADERS}         ${JOBGUI_COLOR_SOURCES}
    ${JOBGUI_TEXT_HEADERS}          ${JOBGUI_TEXT_SOURCES}
    ${JOBGUI_CONTAINERS_HEADERS}    ${JOBGUI_CONTAINERS_SOURCES}
    ${JOBGUI_LAYOUTS_HEADERS}       ${JOBGUI_LAYOUTS_SOURCES}
    ${JOBGUI_ELEMENTS_HEADERS}      ${JOBGUI_ELEMENTS_SOURCES}
)

set(JOBGUI_PC_DEFINITIONS "")

if(BUILD_SHARED_LIBS)
    add_library(JosephsOddBuilder_Gui SHARED ${JOBGUI_COMPILE_THIS})
else()
    add_library(JosephsOddBuilder_Gui STATIC ${JOBGUI_COMPILE_THIS})

    target_compile_definitions(JosephsOddBuilder_Gui PUBLIC
        JOBGUI_STATIC_DEFINE
    )

    set(JOBGUI_PC_DEFINITIONS "-DJOBGUI_STATIC_DEFINE")
endif()

add_library(Job::Gui ALIAS JosephsOddBuilder_Gui)

set(JOB_GUI_EXPORT_FILE "${CMAKE_CURRENT_BINARY_DIR}/jobgui_export.h")

generate_export_header(JosephsOddBuilder_Gui
    BASE_NAME JOBGUI
    EXPORT_FILE_NAME "${JOB_GUI_EXPORT_FILE}"
)

set_target_properties(JosephsOddBuilder_Gui PROPERTIES
    EXPORT_NAME Gui
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    OUTPUT_NAME "JobGui"
    LINKER_LANGUAGE CXX
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON
)

target_compile_options(JosephsOddBuilder_Gui PRIVATE
    -freflection
    -fcontracts
)

target_link_options(JosephsOddBuilder_Gui PRIVATE
    -fcontracts
)

target_link_libraries(JosephsOddBuilder_Gui
    PUBLIC
        Job::Core
        Job::Threads
        Job::IO
        Job::Render
        PkgConfig::Harfbuzz
    PRIVATE
        Threads::Threads
        atomic
)

target_include_directories(JosephsOddBuilder_Gui PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_gui>
)

install(TARGETS JosephsOddBuilder_Gui
    EXPORT JobGuiTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_gui
)

install(FILES
    ${JOBGUI_HEADERS}
    ${JOB_GUI_EXPORT_FILE}
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_gui
)

# [header groups]
set(JOBGUI_HEADER_GROUPS
    COLOR
    TEXT
    CONTAINERS
    LAYOUTS
    ELEMENTS
)

set(JOBGUI_PC_INCLUDE_FLAGS "")

foreach(GROUP IN LISTS JOBGUI_HEADER_GROUPS)
    if(JOBGUI_${GROUP}_HEADERS)
        string(TOLOWER "${GROUP}" GROUP_DIR)

        target_include_directories(JosephsOddBuilder_Gui PUBLIC
            $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/${GROUP_DIR}>
            $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_gui/${GROUP_DIR}>
        )

        install(FILES ${JOBGUI_${GROUP}_HEADERS}
            DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_gui/${GROUP_DIR}
        )

        string(APPEND JOBGUI_PC_INCLUDE_FLAGS
            " -I\${includedir}/${GROUP_DIR}"
        )
    endif()
endforeach()

# [pkgconfig]
set(PKGCONFIG_INSTALL_DIR "${CMAKE_INSTALL_LIBDIR}/pkgconfig")
set(PKGCONFIG_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobGui.pc")

configure_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/JobGui.pc.in"
    "${PKGCONFIG_FILE}"
    @ONLY
)

install(FILES "${PKGCONFIG_FILE}"
    DESTINATION "${PKGCONFIG_INSTALL_DIR}"
)

# [cmake package]
set(JOBGUI_CMAKE_INSTALL_DIR "${CMAKE_INSTALL_LIBDIR}/cmake/JobGui")

configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/JobGuiConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/JobGuiConfig.cmake"
    INSTALL_DESTINATION "${JOBGUI_CMAKE_INSTALL_DIR}"
)

write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/JobGuiConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)

install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/JobGuiConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/JobGuiConfigVersion.cmake"
    DESTINATION "${JOBGUI_CMAKE_INSTALL_DIR}"
)

install(EXPORT JobGuiTargets
    FILE JobGuiTargets.cmake
    NAMESPACE Job::
    DESTINATION "${JOBGUI_CMAKE_INSTALL_DIR}"
)