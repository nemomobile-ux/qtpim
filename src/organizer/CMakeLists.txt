set(TARGET Qt6Organizer)

set(PUBLIC_HEADERS
    qorganizercollection.h
    qorganizercollectionchangeset.h
    qorganizercollectionid.h
    qorganizerabstractrequest.h
    qorganizeritemchangeset.h
    qorganizeritemdetail.h
    qorganizeritemfetchhint.h
    qorganizeritemfilter.h
    qorganizeritem.h
    qorganizeritemid.h
    qorganizeritemobserver.h
    qorganizermanager.h
    qorganizermanagerengine.h
    qorganizermanagerenginefactory.h
    qorganizerrecurrencerule.h
    qorganizeritemsortorder.h
    qorganizerglobal.h
    qorganizer.h
    details/qorganizereventtime.h
    details/qorganizeritemaudiblereminder.h
    details/qorganizeritemcomment.h
    details/qorganizeritemdescription.h
    details/qorganizeritemdisplaylabel.h
    details/qorganizeritememailreminder.h
    details/qorganizeritemguid.h
    details/qorganizeritemlocation.h
    details/qorganizeritemparent.h
    details/qorganizeritempriority.h
    details/qorganizeritemrecurrence.h
    details/qorganizeritemreminder.h
    details/qorganizeritemtag.h
    details/qorganizeritemtimestamp.h
    details/qorganizeritemtype.h
    details/qorganizeritemversion.h
    details/qorganizeritemvisualreminder.h
    details/qorganizeritemdetails.h
    details/qorganizerjournaltime.h
    details/qorganizertodoprogress.h
    details/qorganizertodotime.h
    details/qorganizeritemextendeddetail.h
    details/qorganizereventattendee.h
    details/qorganizereventrsvp.h
    details/qorganizeritemclassification.h
    filters/qorganizeritemfilters.h
    filters/qorganizeritemdetailfilter.h
    filters/qorganizeritemdetailfieldfilter.h
    filters/qorganizeritemdetailrangefilter.h
    filters/qorganizeritemintersectionfilter.h
    filters/qorganizeriteminvalidfilter.h
    filters/qorganizeritemidfilter.h
    filters/qorganizeritemcollectionfilter.h
    filters/qorganizeritemunionfilter.h
    items/qorganizeritems.h
    items/qorganizerevent.h
    items/qorganizereventoccurrence.h
    items/qorganizerjournal.h
    items/qorganizernote.h
    items/qorganizertodo.h
    items/qorganizertodooccurrence.h
    requests/qorganizeritemrequests.h
    requests/qorganizercollectionfetchrequest.h
    requests/qorganizercollectionremoverequest.h
    requests/qorganizercollectionsaverequest.h
    requests/qorganizeritemfetchrequest.h
    requests/qorganizeritemfetchforexportrequest.h
    requests/qorganizeritemfetchbyidrequest.h
    requests/qorganizeritemoccurrencefetchrequest.h
    requests/qorganizeritemidfetchrequest.h
    requests/qorganizeritemremoverequest.h
    requests/qorganizeritemsaverequest.h
    requests/qorganizeritemremovebyidrequest.h
)

set(PRIVATE_HEADERS
    qorganizercollection_p.h
    qorganizercollectionchangeset_p.h
    qorganizerabstractrequest_p.h
    qorganizeritemchangeset_p.h
    qorganizeritem_p.h
    qorganizeritemdetail_p.h
    qorganizeritemfilter_p.h
    qorganizeritemfetchhint_p.h
    qorganizermanager_p.h
    qorganizerrecurrencerule_p.h
    qorganizeritemsortorder_p.h
    filters/qorganizeritemdetailfilter_p.h
    filters/qorganizeritemdetailfieldfilter_p.h
    filters/qorganizeritemdetailrangefilter_p.h
    filters/qorganizeritemintersectionfilter_p.h
    filters/qorganizeritemidfilter_p.h
    filters/qorganizeritemcollectionfilter_p.h
    filters/qorganizeritemunionfilter_p.h
    requests/qorganizeritemrequests_p.h
)

set(SOURCES
    qorganizercollection.cpp
    qorganizercollectionchangeset.cpp
    qorganizercollectionid.cpp
    qorganizerabstractrequest.cpp
    qorganizeritemchangeset.cpp
    qorganizeritem.cpp
    qorganizeritemdetail.cpp
    qorganizeritemfetchhint.cpp
    qorganizeritemfilter.cpp
    qorganizeritemid.cpp
    qorganizeritemobserver.cpp
    qorganizermanager.cpp
    qorganizermanagerengine.cpp
    qorganizermanagerenginefactory.cpp
    qorganizerrecurrencerule.cpp
    qorganizeritemsortorder.cpp
    qorganizermanager_p.cpp
    details/qorganizeritemdetails.cpp
    filters/qorganizeritemdetailfilter.cpp
    filters/qorganizeritemdetailfieldfilter.cpp
    filters/qorganizeritemdetailrangefilter.cpp
    filters/qorganizeritemintersectionfilter.cpp
    filters/qorganizeriteminvalidfilter.cpp
    filters/qorganizeritemidfilter.cpp
    filters/qorganizeritemcollectionfilter.cpp
    filters/qorganizeritemunionfilter.cpp
    items/qorganizerevent.cpp
    items/qorganizereventoccurrence.cpp
    items/qorganizerjournal.cpp
    items/qorganizernote.cpp
    items/qorganizertodo.cpp
    items/qorganizertodooccurrence.cpp
    requests/qorganizercollectionfetchrequest.cpp
    requests/qorganizercollectionremoverequest.cpp
    requests/qorganizercollectionsaverequest.cpp
    requests/qorganizeritemfetchrequest.cpp
    requests/qorganizeritemfetchforexportrequest.cpp
    requests/qorganizeritemfetchbyidrequest.cpp
    requests/qorganizeritemoccurrencefetchrequest.cpp
    requests/qorganizeritemidfetchrequest.cpp
    requests/qorganizeritemremoverequest.cpp
    requests/qorganizeritemsaverequest.cpp
    requests/qorganizeritemremovebyidrequest.cpp
)

set(PUBLIC_DIR ${CMAKE_CURRENT_BINARY_DIR}/include/QtOrganizer/)
set(PRIVATE_DIR ${PUBLIC_DIR}/private)
file(MAKE_DIRECTORY ${PRIVATE_DIR})

foreach(header ${PRIVATE_HEADERS})
    file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/${header} DESTINATION ${PRIVATE_DIR})
endforeach()

foreach(header ${PUBLIC_HEADERS})
    file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/${header} DESTINATION ${PUBLIC_DIR})
endforeach()

add_library(${TARGET} SHARED
    ${SOURCES}
    ${PUBLIC_HEADERS}
    ${PRIVATE_HEADERS}
    Qt6OrganizerConfig.cmake.in
)

set_target_properties(${TARGET} PROPERTIES
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    PUBLIC_HEADER "${PUBLIC_HEADERS}"
)

target_include_directories(${TARGET}
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
        ${CMAKE_CURRENT_SOURCE_DIR}/details
        ${CMAKE_CURRENT_SOURCE_DIR}/filters
        ${CMAKE_CURRENT_SOURCE_DIR}/items
        ${CMAKE_CURRENT_SOURCE_DIR}/requests
        ${CMAKE_CURRENT_BINARY_DIR}/include
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/qt6/QtOrganizer>
)

target_link_libraries(${TARGET}
    PUBLIC
        Qt6::Core
        Qt6::Gui
        Qt6::Sql
    PRIVATE
        Qt6::CorePrivate
)

set(CONFIG_INSTALL_DIR ${CMAKE_INSTALL_LIBDIR}/cmake/Qt6Organizer)

write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6OrganizerConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)

configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/Qt6OrganizerConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6OrganizerConfig.cmake
    INSTALL_DESTINATION ${CONFIG_INSTALL_DIR}
    PATH_VARS CMAKE_INSTALL_INCLUDEDIR
)

install(TARGETS ${TARGET}
    EXPORT Qt6PimTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/qt6/QtOrganizer
)

install(EXPORT Qt6PimTargets
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/Qt6Organizer
    NAMESPACE Qt6::
    FILE Qt6OrganizerTargets.cmake
)

install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6OrganizerConfig.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6OrganizerConfigVersion.cmake
    DESTINATION ${CONFIG_INSTALL_DIR}
)
