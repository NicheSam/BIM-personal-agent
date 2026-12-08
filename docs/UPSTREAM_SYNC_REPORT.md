# REVIT_MCP_study Upstream Audit

Generated: 2026-12-08T06:34:20.376Z

## Baseline

- Pinned commit: `cfe073951fa1e43792f9d93f015d7b82416df621`
- Vendored baseline valid: `true`
- Agent internal tools: `173`
- Agent-owned tools: `create_family_file`, `create_lighting_family_file`, `create_parametric_cabinet_files`, `execute_dynamic_csharp`, `get_task_context`, `inspect_element_context`

## Audited Upstream

- Ref: `origin/main`
- Commit: `e29f3986cc07a8e255b6b1e4f99759be4f7e5acb`
- Commit date: `2026-12-08T14:00:17+08:00`
- Runtime tool names: `262`
- Exact overlap with Agent catalog: `165`

## Upstream-only Tools (97)

- `align_structural_framing`
- `analyze_tall_partition_rooms`
- `audit_room_egress`
- `auto_convert_rotated_viewport_patterns`
- `auto_dimension_walls`
- `auto_layout_sheets`
- `batch_create_rc_filled_region`
- `calculate_exterior_wall_scaffold_perimeter`
- `calculate_room_scaffold_perimeters`
- `calculate_selected_detail_line_perimeter`
- `camera_version`
- `check_sanitary_fixture_requirements`
- `close_document`
- `convert_drafting_to_model_pattern`
- `copy_camera_to_level`
- `copy_template_filter_overrides`
- `create_camera_sheet`
- `create_curtain_wall_elevations`
- `create_dimensions_from_references`
- `create_family_instances_from_dwg_blocks`
- `create_floor_area_formula`
- `create_green_material`
- `create_grids`
- `create_grids_from_dwg`
- `create_material`
- `create_material_by_domain`
- `create_multi_layer_type`
- `create_opening_types`
- `create_rc_filled_region`
- `create_room_filled_regions`
- `create_sequence_numbers`
- `create_sheet_with_views`
- `create_single_material_type`
- `create_stair_tread_numbers`
- `create_wall_sweeps`
- `diagnose_curtain_wall_elevation_dimensions`
- `diagnose_curtain_wall_elevation_direction`
- `diagnose_curtain_wall_elevation_directions`
- `duplicate_element_type`
- `duplicate_type_only`
- `duplicate_views_with_detailing`
- `generate_egress_sheet_note`
- `get_all_materials`
- `get_camera_info`
- `get_door_window_coordinates`
- `get_dwg_block_instances`
- `get_element_faces_in_view`
- `get_link_display_settings`
- `get_linked_stairs`
- `get_material_graphics`
- `get_room_door_counts`
- `get_room_window_counts`
- `get_space_centroid`
- `get_template_filter_overrides`
- `get_view_dimension_references`
- `get_view_extents`
- `get_view_range`
- `inject_green_material_into_family`
- `list_cameras`
- `list_open_documents`
- `load_shared_parameters`
- `open_document`
- `place_family_instances`
- `preview_dwg_grids`
- `preview_family_instances_from_dwg_blocks`
- `relink_material_images`
- `reload_links`
- `remap_room_finish_codes`
- `renumber_parking_spaces`
- `renumber_rooms_by_level`
- `rfa_add_parameter`
- `rfa_align_to_reference_plane`
- `rfa_create_blend`
- `rfa_create_dimension`
- `rfa_create_extrusion`
- `rfa_create_reference_line`
- `rfa_create_reference_plane`
- `rfa_create_sweep`
- `rfa_get_document_info`
- `rfa_set_family_type`
- `run_camera_keyplan`
- `run_camera_overview`
- `save_document`
- `set_3d_section_box`
- `set_camera_pose`
- `set_green_material_type_parameters`
- `set_layout_boundary`
- `set_link_display_settings`
- `set_material_graphics`
- `set_material_surface_pattern`
- `set_project_units`
- `set_section_box`
- `set_view_range`
- `set_view_template_controls`
- `set_viewport_title_position`
- `sync_ifc_structural_to_native`
- `sync_room_ceiling_finish_from_ceilings`

## Agent-only Tools (8)

- `create_family_file`
- `create_lighting_family_file`
- `create_parametric_cabinet_files`
- `execute_dynamic_csharp`
- `get_task_context`
- `inspect_element_context`
- `unjoin_column_joins`
- `unjoin_wall_joins`

> This is a name-level audit. Do not publish new catalog entries until the corresponding Revit runtime implementation passes build and smoke tests.
