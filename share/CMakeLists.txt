# Copyright ACCESS-NRI and contributors. See the top-level COPYRIGHT file for details.
# SPDX-License-Identifier: Apache-2.0

### Preprocess

# Find the genf90.pl script
find_program(GENF90 genf90.pl PATHS ${CMAKE_CURRENT_SOURCE_DIR}/genf90 REQUIRED)

# Use genf90.pl to generate .F90 source files from .F90.in template files
set(GENF90_TEMPLATES
  CESM_share/src/util/shr_assert_mod.F90.in 
  CESM_share/src/science/shr_frz_mod.F90.in 
  CESM_share/src/util/shr_infnan_mod.F90.in
)
set(GENF90_SOURCES)
foreach(f IN LISTS GENF90_TEMPLATES)
    # Strip off the .in to get the Fortran file name
    get_filename_component(name ${f} NAME_WE)

    set(template_file ${CMAKE_CURRENT_SOURCE_DIR}/${f})
    set(fortran_file ${CMAKE_CURRENT_BINARY_DIR}/${name}.F90)

    # Process the template to create the Fortran source file
    add_custom_command(
        OUTPUT  ${fortran_file}
        COMMAND ${GENF90} ${template_file} >${fortran_file}
        DEPENDS ${template_file} ${GENF90}
        COMMENT "Preprocessing ${f} → ${name}.F90"
    )

    list(APPEND GENF90_SOURCES ${fortran_file})
endforeach()

# Mark the processed source files as generated
set_source_files_properties(${GENF90_SOURCES}
    PROPERTIES GENERATED TRUE
)

### Definitions

## share library
add_fortran_library(share mod/share STATIC)
add_library(Access3::share ALIAS share)
target_include_directories(share PUBLIC "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/CESM_share/include>")
if(CMAKE_Fortran_COMPILER_ID MATCHES "GNU")
  target_compile_definitions(share PRIVATE CPRGNU NAMING=_ADD_UNDERSCORE FORTRANUNDERSCORE)
elseif(CMAKE_Fortran_COMPILER_ID MATCHES "Intel")
  target_compile_definitions(share PRIVATE CPRINTEL NAMING=_ADD_UNDERSCORE FORTRANUNDERSCORE)
elseif(CMAKE_Fortran_COMPILER_ID MATCHES "NVHPC")
  # CESM uses CPRPGI for NVHPC
  target_compile_definitions(share PRIVATE CPRPGI NAMING=_ADD_UNDERSCORE FORTRANUNDERSCORE)
endif()
target_link_libraries(share
  PUBLIC ESMF::ESMF MPI::MPI_Fortran
  PRIVATE Access3::timing PIO::PIO_Fortran
)
target_sources(share PRIVATE
  # Sources generated from .F90.in template files
  ${GENF90_SOURCES}

  # Modules shared among several components
  CESM_share/include/shr_assert.h
  CESM_share/src/util/nuopc_shr_methods.F90
  CESM_share/src/util/shr_abort_mod.F90
  CESM_share/src/util/shr_cal_mod.F90
  CESM_share/src/const/shr_const_mod.F90
  CESM_share/src/util/shr_file_mod.F90
  CESM_share/src/const/shr_kind_mod.F90
  CESM_share/src/util/shr_log_mod.F90
  CESM_share/src/util/shr_mem_mod.F90
  CESM_share/src/util/shr_mpi_mod.F90
  CESM_share/src/util/shr_nl_mod.F90
  CESM_share/src/science/shr_orb_mod.F90
  CESM_share/src/util/shr_pio_mod.F90
  CESM_share/src/science/shr_precip_mod.F90
  CESM_share/src/util/shr_reprosum_mod.F90
  CESM_share/src/util/shr_reprosumx86.c
  CESM_share/src/util/shr_strconvert_mod.F90
  CESM_share/src/util/shr_string_mod.F90
  CESM_share/src/util/shr_sys_mod.F90
  CESM_share/src/util/shr_timer_mod.F90
  CESM_share/src/science/shr_wv_sat_mod.F90
  CESM_share/src/science/water_isotopes.F90
  CESM_share/src/coupling/shr_wtracers_mod.F90
  CESM_share/src/const/shr_water_species_mod.F90
  # Moved from CMEPS (cesm/flux_atmocn, cesm/nuopc_cap_share) in share1.1.23 / cmeps1.1.78
  CESM_share/src/science/shr_flux_mod.F90
  CESM_share/src/coupling/glc_elevclass_mod.F90
  CESM_share/src/coupling/shr_lnd2rof_tracers_mod.F90

  # The following file is a stub.
  CESM_share/src/stubs/access3/mct_mod.F90
)

if(CMAKE_Fortran_COMPILER_ID MATCHES "Intel")
  # CESM reduces the precision and increases speed for the following file
  set_source_files_properties(CESM_share/src/science/shr_wv_sat_mod.F90 PROPERTIES COMPILE_FLAGS "-fimf-precision=low -fp-model fast")
endif()

## GPTL timing library
add_fortran_library(ACCESS3_timing mod/timing STATIC)
add_library(Access3::timing ALIAS ACCESS3_timing)
target_compile_definitions(ACCESS3_timing PRIVATE NUOPC_INTERFACE HAVE_MPI)
if(CMAKE_Fortran_COMPILER_ID MATCHES "GNU")
  target_compile_definitions(ACCESS3_timing PRIVATE CPRGNU NAMING=_ADD_UNDERSCORE FORTRANUNDERSCORE)
elseif(CMAKE_Fortran_COMPILER_ID MATCHES "Intel")
  target_compile_definitions(ACCESS3_timing PRIVATE CPRINTEL NAMING=_ADD_UNDERSCORE FORTRANUNDERSCORE)
elseif(CMAKE_Fortran_COMPILER_ID MATCHES "NVHPC")
  target_compile_definitions(ACCESS3_timing PRIVATE CPRPGI NAMING=_ADD_UNDERSCORE FORTRANUNDERSCORE)
endif()
target_link_libraries(ACCESS3_timing 
  PUBLIC ESMF::ESMF MPI::MPI_Fortran
  )
target_sources(ACCESS3_timing PRIVATE
  timing/f_wrappers.c
  timing/gptl.c
  timing/GPTLget_memusage.c
  timing/gptl.h
  timing/gptl.inc
  timing/gptl_papi.c
  timing/GPTLprint_memusage.c
  timing/GPTLutil.c
  timing/perf_mod.F90
  timing/perf_utils.F90
)

### Install and Export

## share library
set_target_properties(share PROPERTIES
  OUTPUT_NAME access-share
  EXPORT_NAME share
)
install(TARGETS share
  EXPORT Access3Shareshare_Targets
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR} COMPONENT Access3Share_RunTime NAMELINK_COMPONENT Access3Share_Development
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR} COMPONENT Access3Share_Development
)
# Fortran module files are a special case, as currently there is no standard
# way of handling them in CMake
target_include_directories(share PUBLIC "$<INSTALL_INTERFACE:${CMAKE_INSTALL_MODULEDIR}/access-share>")
get_target_property(share_moddir share Fortran_MODULE_DIRECTORY)
install(DIRECTORY ${share_moddir}/
  DESTINATION ${CMAKE_INSTALL_MODULEDIR}/access-share
  COMPONENT Access3Share_Development
)
install(EXPORT Access3Shareshare_Targets
  FILE Access3ShareshareTargets.cmake
  NAMESPACE Access3::
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/Access3Share
)

## timing library
set_target_properties(ACCESS3_timing PROPERTIES
  OUTPUT_NAME access-timing
  EXPORT_NAME timing
)
install(TARGETS ACCESS3_timing
  EXPORT Access3Sharetiming_Targets
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR} COMPONENT Access3Share_RunTime NAMELINK_COMPONENT Access3Share_Development
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR} COMPONENT Access3Share_Development
)
# Fortran module files are a special case, as currently there is no standard
# way of handling them in CMake
target_include_directories(ACCESS3_timing PUBLIC "$<INSTALL_INTERFACE:${CMAKE_INSTALL_MODULEDIR}/access-timing>")
get_target_property(timing_moddir ACCESS3_timing Fortran_MODULE_DIRECTORY)
install(DIRECTORY ${timing_moddir}/
  DESTINATION ${CMAKE_INSTALL_MODULEDIR}/access-timing
  COMPONENT Access3Share_Development
)
install(EXPORT Access3Sharetiming_Targets
  FILE Access3SharetimingTargets.cmake
  NAMESPACE Access3::
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/Access3Share
)

