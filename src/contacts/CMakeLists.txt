set(TARGET Qt6Contacts)

set(PUBLIC_HEADERS
    qcontact.h
    qcontactabstractrequest.h
    qcontactaction.h
    qcontactactiondescriptor.h
    qcontactactionfactory.h
    qcontactactiontarget.h
    qcontactchangeset.h
    qcontactcollection.h
    qcontactcollectionchangeset.h
    qcontactcollectionid.h
    qcontactdetail.h
    qcontactfetchhint.h
    qcontactfilter.h
    qcontactid.h
    qcontactmanager.h
    qcontactmanagerengine.h
    qcontactmanagerenginefactory.h
    qcontactobserver.h
    qcontactrelationship.h
    qcontactsortorder.h
    qcontactsglobal.h
    qcontacts.h
    details/qcontactaddress.h
    details/qcontactanniversary.h
    details/qcontactavatar.h
    details/qcontactbirthday.h
    details/qcontactdetails.h
    details/qcontactdisplaylabel.h
    details/qcontactemailaddress.h
    details/qcontactfamily.h
    details/qcontactfavorite.h
    details/qcontactgender.h
    details/qcontactgeolocation.h
    details/qcontactglobalpresence.h
    details/qcontactguid.h
    details/qcontacthobby.h
    details/qcontactname.h
    details/qcontactnickname.h
    details/qcontactnote.h
    details/qcontactonlineaccount.h
    details/qcontactorganization.h
    details/qcontactphonenumber.h
    details/qcontactpresence.h
    details/qcontactringtone.h
    details/qcontactsynctarget.h
    details/qcontacttag.h
    details/qcontacttimestamp.h
    details/qcontacttype.h
    details/qcontacturl.h
    details/qcontactversion.h
    details/qcontactextendeddetail.h
    filters/qcontactactionfilter.h
    filters/qcontactchangelogfilter.h
    filters/qcontactcollectionfilter.h
    filters/qcontactdetailfilter.h
    filters/qcontactdetailrangefilter.h
    filters/qcontactfilters.h
    filters/qcontactidfilter.h
    filters/qcontactintersectionfilter.h
    filters/qcontactinvalidfilter.h
    filters/qcontactrelationshipfilter.h
    filters/qcontactunionfilter.h
    requests/qcontactrequests.h
    requests/qcontactcollectionfetchrequest.h
    requests/qcontactcollectionremoverequest.h
    requests/qcontactcollectionsaverequest.h
    requests/qcontactfetchrequest.h
    requests/qcontactfetchbyidrequest.h
    requests/qcontactidfetchrequest.h
    requests/qcontactsaverequest.h
    requests/qcontactremoverequest.h
    requests/qcontactrelationshipfetchrequest.h
    requests/qcontactrelationshipremoverequest.h
    requests/qcontactrelationshipsaverequest.h
)

set(PRIVATE_HEADERS
    qcontact_p.h
    qcontactabstractrequest_p.h
    qcontactactiondescriptor_p.h
    qcontactactionmanager_p.h
    qcontactactiontarget_p.h
    qcontactchangeset_p.h
    qcontactcollection_p.h
    qcontactcollectionchangeset_p.h
    qcontactdetail_p.h
    qcontactfetchhint_p.h
    qcontactfilter_p.h
    qcontactmanager_p.h
    qcontactrelationship_p.h
    qcontactsortorder_p.h
    qcontactspluginsearch_p.h
    engines/qcontactinvalidbackend_p.h
    filters/qcontactactionfilter_p.h
    filters/qcontactchangelogfilter_p.h
    filters/qcontactcollectionfilter_p.h
    filters/qcontactdetailfilter_p.h
    filters/qcontactdetailrangefilter_p.h
    filters/qcontactidfilter_p.h
    filters/qcontactintersectionfilter_p.h
    filters/qcontactrelationshipfilter_p.h
    filters/qcontactunionfilter_p.h
    requests/qcontactrequests_p.h
)

set(SOURCES
    qcontact.cpp
    qcontactabstractrequest.cpp
    qcontactaction.cpp
    qcontactactiondescriptor.cpp
    qcontactactionfactory.cpp
    qcontactactionmanager_p.cpp
    qcontactactiontarget.cpp
    qcontactchangeset.cpp
    qcontactcollection.cpp
    qcontactcollectionchangeset.cpp
    qcontactcollectionid.cpp
    qcontactdetail.cpp
    qcontactfetchhint.cpp
    qcontactfilter.cpp
    qcontactid.cpp
    qcontactmanager_p.cpp
    qcontactmanager.cpp
    qcontactmanagerengine.cpp
    qcontactmanagerenginefactory.cpp
    qcontactobserver.cpp
    qcontactrelationship.cpp
    qcontactsortorder.cpp
    details/qcontactdetails.cpp
    engines/qcontactinvalidbackend.cpp
    filters/qcontactactionfilter.cpp
    filters/qcontactchangelogfilter.cpp
    filters/qcontactcollectionfilter.cpp
    filters/qcontactdetailfilter.cpp
    filters/qcontactdetailrangefilter.cpp
    filters/qcontactidfilter.cpp
    filters/qcontactintersectionfilter.cpp
    filters/qcontactinvalidfilter.cpp
    filters/qcontactrelationshipfilter.cpp
    filters/qcontactunionfilter.cpp
    requests/qcontactcollectionfetchrequest.cpp
    requests/qcontactcollectionremoverequest.cpp
    requests/qcontactcollectionsaverequest.cpp
    requests/qcontactfetchrequest.cpp
    requests/qcontactfetchbyidrequest.cpp
    requests/qcontactidfetchrequest.cpp
    requests/qcontactsaverequest.cpp
    requests/qcontactremoverequest.cpp
    requests/qcontactrelationshipfetchrequest.cpp
    requests/qcontactrelationshipremoverequest.cpp
    requests/qcontactrelationshipsaverequest.cpp
)


set(PUBLIC_DIR ${CMAKE_CURRENT_BINARY_DIR}/include/QtContacts)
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
    Qt6ContactsConfig.cmake.in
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
        ${CMAKE_CURRENT_SOURCE_DIR}/engines
        ${CMAKE_CURRENT_SOURCE_DIR}/filters
        ${CMAKE_CURRENT_SOURCE_DIR}/requests
        ${CMAKE_CURRENT_BINARY_DIR}/include
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/qt6/QtContacts>
)

target_link_libraries(${TARGET}
    PUBLIC
        Qt6::Core
        Qt6::Gui
        Qt6::Sql
    PRIVATE
        Qt6::CorePrivate
)

set(CONFIG_INSTALL_DIR ${CMAKE_INSTALL_LIBDIR}/cmake/Qt6Contacts)

write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6ContactsConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)

configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/Qt6ContactsConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6ContactsConfig.cmake
    INSTALL_DESTINATION ${CONFIG_INSTALL_DIR}
    PATH_VARS CMAKE_INSTALL_INCLUDEDIR
)

install(TARGETS ${TARGET}
    EXPORT Qt6PimTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/qt6/QtContacts
)

install(EXPORT Qt6PimTargets
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/Qt6Contacts
    NAMESPACE Qt6::
    FILE Qt6ContactsTargets.cmake
)

install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6ContactsConfig.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6ContactsConfigVersion.cmake
    DESTINATION ${CONFIG_INSTALL_DIR}
)


