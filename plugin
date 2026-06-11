<?php
/**
 * Plugin Name: Untold Stories Submissions
 * Description: An animated popup/modal form for user-submitted survivor stories with administrative controls and SMTP email support.
 * Version: 1.3.0
 * Author: StratonAlly
 * License: GPL-2.0+
 * Text Domain: untold-stories
 */

// 4. SECURITY: Protect against direct file access
if (!defined('ABSPATH')) {
    exit;
}

/**
 * ACTIVATION: Flush rewrite rules
 */
function usm_plugin_activate() {
    usm_register_survivor_story_cpt();
    flush_rewrite_rules();
}
register_activation_hook(__FILE__, 'usm_plugin_activate');

/**
 * DEACTIVATION: Flush rewrite rules
 */
function usm_plugin_deactivate() {
    flush_rewrite_rules();
}
register_deactivation_hook(__FILE__, 'usm_plugin_deactivate');

/**
 * CORE FUNCTIONALITY: Custom Post Type (CPT) Registration
 */
function usm_register_survivor_story_cpt() {
    $labels = array(
        'name'                  => _x('Story Submissions', 'Post type general name', 'untold-stories'),
        'singular_name'         => _x('Story Submission', 'Post type singular name', 'untold-stories'),
        'menu_name'             => _x('Story Submissions', 'Admin Menu text', 'untold-stories'),
        'name_admin_bar'        => _x('Story Submission', 'Add New on Toolbar', 'untold-stories'),
        'add_new'               => __('Add New', 'untold-stories'),
        'add_new_item'          => __('Add New Story', 'untold-stories'),
        'new_item'              => __('New Story', 'untold-stories'),
        'edit_item'             => __('Edit Story', 'untold-stories'),
        'view_item'             => __('View Story', 'untold-stories'),
        'all_items'             => __('All Stories', 'untold-stories'),
        'search_items'          => __('Search Stories', 'untold-stories'),
        'parent_item_colon'     => __('Parent Stories:', 'untold-stories'),
        'not_found'             => __('No stories found.', 'untold-stories'),
        'not_found_in_trash'    => __('No stories found in Trash.', 'untold-stories'),
    );

    $args = array(
        'labels'             => $labels,
        'public'             => true,
        'publicly_queryable' => true,
        'show_ui'            => true,
        'show_in_menu'       => true,
        'query_var'          => true,
        'rewrite'            => array('slug' => 'survivor-story'),
        'capability_type'    => 'post',
        'has_archive'        => true,
        'hierarchical'       => false,
        'menu_position'      => 5,
        'menu_icon'          => 'dashicons-format-aside',
        'supports'           => array('title', 'editor', 'thumbnail', 'excerpt', 'author'),
        'show_in_rest'       => true,
        'exclude_from_search' => false,
        'can_export'         => true,
        'orderby'            => 'date',
        'order'              => 'DESC',
    );

    register_post_type('survivor_story', $args);
}
add_action('init', 'usm_register_survivor_story_cpt');

/**
 * 3rd THING: ADMIN SETTINGS PAGE (With SMTP Config)
 */
function usm_add_settings_page() {
    add_submenu_page(
        'edit.php?post_type=survivor_story',
        __('Settings', 'untold-stories'),
        __('Settings', 'untold-stories'),
        'manage_options',
        'usm-settings',
        'usm_render_settings_page'
    );
}
add_action('admin_menu', 'usm_add_settings_page');

function usm_register_settings() {
    register_setting('usm_settings_group', 'usm_admin_notification_email');
    register_setting('usm_settings_group', 'usm_smtp_host');
    register_setting('usm_settings_group', 'usm_smtp_port');
    register_setting('usm_settings_group', 'usm_smtp_username');
    register_setting('usm_settings_group', 'usm_smtp_password');
    register_setting('usm_settings_group', 'usm_smtp_encryption');
    register_setting('usm_settings_group', 'usm_from_email');
    register_setting('usm_settings_group', 'usm_from_name');
}
add_action('admin_init', 'usm_register_settings');

function usm_render_settings_page() {
    ?>
    <div class="wrap">
        <h1><?php _e('Story Submission Settings', 'untold-stories'); ?></h1>
        <form method="post" action="options.php">
            <?php
            settings_fields('usm_settings_group');
            do_settings_sections('usm_settings_group');
            ?>
            
            <h2><?php _e('Notification Settings', 'untold-stories'); ?></h2>
            <table class="form-table">
                <tr valign="top">
                    <th scope="row"><?php _e('Notification Email Address', 'untold-stories'); ?></th>
                    <td>
                        <input type="email" name="usm_admin_notification_email" value="<?php echo esc_attr(get_option('usm_admin_notification_email', get_option('admin_email'))); ?>" class="regular-text" required />
                        <p class="description"><?php _e('New story submissions will be sent to this email address.', 'untold-stories'); ?></p>
                    </td>
                </tr>
            </table>

            <h2><?php _e('SMTP Configuration (Reliable Email Delivery)', 'untold-stories'); ?></h2>
            <p class="description"><?php _e('If emails are not being received, configure SMTP settings below. You can use Gmail, SendGrid, or any other SMTP provider.', 'untold-stories'); ?></p>
            <table class="form-table">
                <tr valign="top">
                    <th scope="row"><?php _e('From Email', 'untold-stories'); ?></th>
                    <td>
                        <input type="email" name="usm_from_email" value="<?php echo esc_attr(get_option('usm_from_email', get_option('admin_email'))); ?>" class="regular-text" />
                        <p class="description"><?php _e('The email address that notifications are sent from.', 'untold-stories'); ?></p>
                    </td>
                </tr>
                <tr valign="top">
                    <th scope="row"><?php _e('From Name', 'untold-stories'); ?></th>
                    <td>
                        <input type="text" name="usm_from_name" value="<?php echo esc_attr(get_option('usm_from_name', get_bloginfo('name'))); ?>" class="regular-text" />
                        <p class="description"><?php _e('The name that appears as the sender.', 'untold-stories'); ?></p>
                    </td>
                </tr>
                <tr valign="top">
                    <th scope="row"><?php _e('SMTP Host', 'untold-stories'); ?></th>
                    <td>
                        <input type="text" name="usm_smtp_host" value="<?php echo esc_attr(get_option('usm_smtp_host', '')); ?>" class="regular-text" placeholder="e.g. smtp.gmail.com" />
                    </td>
                </tr>
                <tr valign="top">
                    <th scope="row"><?php _e('SMTP Port', 'untold-stories'); ?></th>
                    <td>
                        <input type="number" name="usm_smtp_port" value="<?php echo esc_attr(get_option('usm_smtp_port', 587)); ?>" class="small-text" />
                        <p class="description"><?php _e('Common ports: 587 (TLS), 465 (SSL)', 'untold-stories'); ?></p>
                    </td>
                </tr>
                <tr valign="top">
                    <th scope="row"><?php _e('SMTP Encryption', 'untold-stories'); ?></th>
                    <td>
                        <select name="usm_smtp_encryption">
                            <option value="tls" <?php selected(get_option('usm_smtp_encryption', 'tls'), 'tls'); ?>><?php _e('TLS (Recommended)', 'untold-stories'); ?></option>
                            <option value="ssl" <?php selected(get_option('usm_smtp_encryption'), 'ssl'); ?>><?php _e('SSL', 'untold-stories'); ?></option>
                            <option value="" <?php selected(get_option('usm_smtp_encryption'), ''); ?>><?php _e('None', 'untold-stories'); ?></option>
                        </select>
                    </td>
                </tr>
                <tr valign="top">
                    <th scope="row"><?php _e('SMTP Username', 'untold-stories'); ?></th>
                    <td>
                        <input type="text" name="usm_smtp_username" value="<?php echo esc_attr(get_option('usm_smtp_username', '')); ?>" class="regular-text" />
                    </td>
                </tr>
                <tr valign="top">
                    <th scope="row"><?php _e('SMTP Password', 'untold-stories'); ?></th>
                    <td>
                        <input type="password" name="usm_smtp_password" value="<?php echo esc_attr(get_option('usm_smtp_password', '')); ?>" class="regular-text" />
                        <p class="description"><?php _e('For Gmail, use an App Password instead of your regular password.', 'untold-stories'); ?></p>
                    </td>
                </tr>
            </table>
            <?php submit_button(); ?>
        </form>
    </div>
    <?php
}

/**
 * Configure PHPMailer to use SMTP settings
 */
function usm_smtp_config($phpmailer) {
    $smtp_host = get_option('usm_smtp_host');
    if (!empty($smtp_host)) {
        $phpmailer->isSMTP();
        $phpmailer->Host = $smtp_host;
        $phpmailer->SMTPAuth = true;
        $phpmailer->Port = get_option('usm_smtp_port', 587);
        $phpmailer->Username = get_option('usm_smtp_username');
        $phpmailer->Password = get_option('usm_smtp_password');
        $encryption = get_option('usm_smtp_encryption', 'tls');
        if (!empty($encryption)) {
            $phpmailer->SMTPSecure = $encryption;
        }
    }
    
    $from_email = get_option('usm_from_email');
    if (!empty($from_email)) {
        $phpmailer->From = $from_email;
    }
    $from_name = get_option('usm_from_name');
    if (!empty($from_name)) {
        $phpmailer->FromName = $from_name;
    }
}
add_action('phpmailer_init', 'usm_smtp_config');

/**
 * ADMIN: Add Custom Columns for the CPT
 */
function usm_set_custom_edit_survivor_story_columns($columns) {
    $new_columns = array();
    foreach($columns as $key => $value) {
        if ($key === 'date') {
            $new_columns['author_alias'] = __('Author Alias', 'untold-stories');
        }
        $new_columns[$key] = $value;
    }
    return $new_columns;
}
add_filter('manage_survivor_story_posts_columns', 'usm_set_custom_edit_survivor_story_columns');

function usm_custom_survivor_story_column($column, $post_id) {
    if ($column === 'author_alias') {
        echo esc_html(get_post_meta($post_id, '_author_alias', true) ?: 'Anonymous');
    }
}
add_action('manage_survivor_story_posts_custom_column', 'usm_custom_survivor_story_column', 10, 2);

/**
 * FRONT-END: Register Shortcode [survivor_story_form_trigger]
 */
function usm_shortcode_trigger($atts) {
    wp_enqueue_style('usm-styles');
    wp_enqueue_script('usm-scripts');

    ob_start(); ?>
    <button id="usm-modal-trigger" class="usm-trigger-button">
        SUBMIT YOUR STORY ↗
    </button>
    <?php
    return ob_get_clean();
}
add_shortcode('survivor_story_form_trigger', 'usm_shortcode_trigger');

/**
 * FRONT-END: Register Shortcode [survivor_stories_list]
 * Displays published survivor stories in the exact card layout from the design
 */
function usm_stories_list_shortcode($atts) {
    $atts = shortcode_atts(array(
        'posts_per_page' => 6,
    ), $atts);

    $query = new WP_Query(array(
        'post_type'      => 'survivor_story',
        'post_status'    => 'publish',
        'posts_per_page' => $atts['posts_per_page'],
        'orderby'        => 'date',
        'order'          => 'DESC',
    ));

    if (!$query->have_posts()) {
        return '<p class="usm-no-stories">' . __('No stories published yet.', 'untold-stories') . '</p>';
    }

    wp_enqueue_style('usm-styles');

    ob_start(); ?>
    <div class="usm-stories-grid">
        <?php 
        $count = 0;
        while ($query->have_posts()) : $query->the_post(); 
            $count++;
            $author_alias = get_post_meta(get_the_ID(), '_author_alias', true) ?: 'Anonymous';
            
            if ($count === 3) : ?>
                <div class="usm-quote-card">
                    <p>“I really hope sharing my story will help others in one way or another and I can certainly say that it will help me be more open with my story.”</p>
                </div>
            <?php endif; ?>

            <div class="usm-story-card">
                <div class="usm-card-header">
                    <div class="usm-badge-group">
                        <span class="usm-badge usm-badge-light">STORY</span>
                        <span class="usm-badge usm-badge-green">From <?php echo esc_html($author_alias); ?></span>
                    </div>
                    <div class="usm-flag-icon">
                        <svg width="24" height="24" viewBox="0 0 512 512"><circle cx="256" cy="256" r="256" fill="#eee"/><path d="M512 256c0-23.4-3.1-46.1-9-67.6H231.5v45.1h275.6c1.3 7.3 1.9 14.8 1.9 22.5s-.6 15.2-1.9 22.5H231.5v45.1h271.5c5.9-21.5 9-44.2 9-67.6z" fill="#d80027"/><path d="M434.4 391.3H231.5v45.1h136.2c22.5-12.7 44.7-27.8 66.7-45.1zM320.5 75.6c-29.2-13.4-60.6-21.8-93.5-24.5v47.1h60.3c11.2-8.3 22.3-15.8 33.2-22.6z" fill="#d80027"/><path d="M231.5 51.1C118.4 51.1 26.7 142.8 26.7 256s91.7 204.9 204.8 204.9V51.1z" fill="#0052b4"/><path d="M129.1 143.2l12.5 38.5h40.5l-32.8 23.8 12.5 38.5-32.8-23.8-32.8 23.8 12.5-38.5-32.8-23.8h40.5zM129.1 278.4l10.3 31.7h33.3l-27 19.6 10.3 31.7-27-19.6-27 19.6 10.3-31.7-27-19.6h33.3zM189.6 210.8l10.3 31.7h33.3l-27 19.6 10.3 31.7-27-19.6-27 19.6 10.3-31.7-27-19.6h33.3zM68.5 210.8l10.3 31.7h33.3l-27 19.6 10.3 31.7-27-19.6-27 19.6 10.3-31.7-27-19.6h33.3z" fill="#eee"/></svg>
                    </div>
                </div>
                <h3 class="usm-card-title"><?php the_title(); ?></h3>
                <div class="usm-card-content">
                    <?php echo wp_trim_words(get_the_content(), 50, '...'); ?>
                </div>
            </div>
        <?php endwhile; wp_reset_postdata(); ?>
    </div>
    <?php
    return ob_get_clean();
}
add_shortcode('survivor_stories_list', 'usm_stories_list_shortcode');

/**
 * FRONT-END: Enqueue Assets
 */
function usm_enqueue_assets() {
    wp_register_style('usm-styles', false);
    wp_enqueue_style('usm-styles');
    wp_add_inline_style('usm-styles', "
        :root {
            --usm-primary: #0A643C;
            --usm-primary-dark: #005A32;
            --usm-accent-start: #7C62FF;
            --usm-accent-end: #FF6464;
            --usm-white: #FFFFFF;
            --usm-text-dark: #1D1D1B;
            --usm-border-radius: 50px;
            --usm-input-radius: 12px;
            --usm-transition: cubic-bezier(0.16, 1, 0.3, 1);
        }

        .usm-modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.4);
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            z-index: 99999;
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.4s var(--usm-transition), visibility 0.4s var(--usm-transition);
        }

        .usm-modal-overlay.is-active {
            opacity: 1;
            visibility: visible;
        }

        .usm-modal-card {
            background: var(--usm-white);
            width: 90%;
            max-width: 600px;
            padding: 60px 55px;
            border-radius: var(--usm-border-radius);
            position: relative;
            transform: translateY(50px) scale(0.95);
            transition: transform 0.6s var(--usm-transition);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            overflow-y: auto;
            max-height: 90vh;
        }

        .usm-modal-overlay.is-active .usm-modal-card {
            transform: translateY(0) scale(1);
        }

        .usm-modal-close {
            position: absolute;
            top: 30px;
            right: 35px;
            background: none;
            border: none;
            font-size: 32px;
            line-height: 1;
            cursor: pointer;
            color: var(--usm-text-dark);
            opacity: 0.5;
            transition: opacity 0.3s ease;
        }

        .usm-modal-close:hover {
            opacity: 1;
        }

        .usm-modal-title {
            font-family: 'Recoleta', serif;
            font-size: 36px;
            font-weight: 500;
            color: var(--usm-primary);
            margin: 0 0 10px;
            line-height: 1.2;
        }

        .usm-modal-subtitle {
            font-size: 16px;
            color: #666;
            margin-bottom: 30px;
        }

        .usm-form-group {
            margin-bottom: 20px;
            text-align: left;
        }

        .usm-form-group label {
            display: block;
            font-weight: 600;
            margin-bottom: 8px;
            font-size: 14px;
            color: var(--usm-text-dark);
        }

        .usm-form-group label .required {
            color: var(--usm-accent-end);
        }

        .usm-form-group input,
        .usm-form-group textarea {
            width: 100%;
            padding: 15px 20px;
            border: 1.5px solid #E0E0E0;
            border-radius: var(--usm-input-radius);
            font-family: inherit;
            font-size: 15px;
            transition: border-color 0.3s ease, box-shadow 0.3s ease;
            box-sizing: border-box;
            background: var(--usm-white);
            color: var(--usm-text-dark);
        }

        .usm-form-group input:focus,
        .usm-form-group textarea:focus {
            outline: none;
            border-color: var(--usm-primary);
            box-shadow: 0 0 0 4px rgba(10, 100, 60, 0.1);
        }

        .usm-submit-button {
            width: 100%;
            background: #FFFFFF !important;
            color: var(--usm-primary) !important;
            border: 2px solid var(--usm-primary);
            padding: 18px;
            border-radius: 30px;
            font-weight: 700;
            font-size: 16px;
            letter-spacing: 1px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-top: 10px;
            box-shadow: 0 4px 12px rgba(10, 100, 60, 0.1);
            visibility: visible !important;
            opacity: 1 !important;
        }

        .usm-submit-button:hover {
            background: var(--usm-primary) !important;
            color: #FFFFFF !important;
            transform: translateY(-2px);
            box-shadow: 0 6px 15px rgba(10, 100, 60, 0.2);
        }

        .usm-submit-button:active {
            transform: translateY(0);
        }

        .usm-submit-button.is-hidden {
            display: none !important;
        }

        .usm-trigger-button {
            background: var(--usm-primary);
            color: white;
            padding: 15px 30px;
            border-radius: 30px;
            border: none;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: inherit;
        }

        .usm-trigger-button:hover {
            background: var(--usm-accent-start);
            transform: scale(1.05);
        }

        .usm-feedback {
            margin: 15px 0;
            padding: 12px;
            border-radius: 8px;
            display: none;
            font-size: 14px;
            text-align: center;
        }

        .usm-feedback.success {
            background: #E7F4EE;
            color: #0A643C;
            display: block;
        }

        .usm-feedback.error {
            background: #FEEBEB;
            color: #D32F2F;
            display: block;
        }

        .btn-loader {
            display: none;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,255,255,0.3);
            border-radius: 50%;
            border-top-color: #fff;
            animation: usm-spin 1s ease-in-out infinite;
            margin-left: 10px;
        }

        @keyframes usm-spin {
            to { transform: rotate(360deg); }
        }

        .usm-submit-button.is-loading .btn-loader {
            display: inline-block;
        }

        body.usm-modal-open {
            overflow: hidden !important;
            padding-right: 15px;
        }

        @media (max-width: 600px) {
            .usm-modal-card {
                padding: 40px 25px;
                width: 95%;
            }
            .usm-modal-title {
                font-size: 28px;
            }
        }

        .usm-stories-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
            width: 100%;
        }

        .usm-story-card {
            background: #FFFFFF;
            border-radius: 30px;
            padding: 40px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            display: flex;
            flex-direction: column;
            text-align: left;
        }

        .usm-card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
        }

        .usm-badge-group {
            display: flex;
            gap: 10px;
        }

        .usm-badge {
            font-size: 14px;
            font-weight: 500;
            padding: 8px 20px;
            border-radius: 30px;
            font-family: 'Recoleta', serif;
            line-height: 1;
            display: inline-flex;
            align-items: center;
            letter-spacing: normal;
            text-transform: none;
        }

        .usm-badge-light {
            background: transparent !important;
            color: #8E8E8E;
            padding-left: 0;
            font-size: 16px;
            letter-spacing: 0.5px;
        }

        .usm-badge-green {
            background: #79C58F;
            color: #FFFFFF;
        }

        .usm-card-title {
            font-family: 'Recoleta', serif;
            font-size: 28px;
            font-weight: 500;
            color: #1D1D1B;
            margin: 0 0 20px;
            line-height: 1.3;
        }

        .usm-card-content {
            font-size: 17px;
            line-height: 1.7;
            color: #444;
            display: -webkit-box;
            -webkit-line-clamp: 6;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .usm-quote-card {
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 40px;
            text-align: left;
        }

        .usm-quote-card p {
            font-family: 'Recoleta', serif;
            font-size: 32px;
            line-height: 1.3;
            color: #FFFFFF;
            font-weight: 500;
            margin: 0;
        }

        .usm-no-stories {
            color: #FFFFFF;
            font-size: 18px;
            opacity: 0.8;
            text-align: center;
            padding: 40px;
        }

        @media (max-width: 768px) {
            .usm-stories-grid {
                grid-template-columns: 1fr;
            }
        }
    ");

    wp_register_script('usm-scripts', false, array(), '1.3.0', true);
    wp_enqueue_script('usm-scripts');
    wp_localize_script('usm-scripts', 'usm_vars', array(
        'ajax_url' => admin_url('admin-ajax.php'),
        'nonce'    => wp_create_nonce('usm_submission_nonce')
    ));
    wp_add_inline_script('usm-scripts', "
        document.addEventListener('DOMContentLoaded', function() {
            const overlay = document.getElementById('usm-modal-overlay');
            const closeBtn = document.getElementById('usm-modal-close');
            const form = document.getElementById('usm-submission-form');
            const feedback = document.getElementById('usm-form-feedback');
            const submitBtn = document.getElementById('usm-submit-btn');

            document.addEventListener('click', function(e) {
                if (e.target && (e.target.id === 'usm-modal-trigger' || e.target.closest('#usm-modal-trigger'))) {
                    e.preventDefault();
                    openModal();
                }
            });

            const openModal = () => {
                overlay.classList.add('is-active');
                document.body.classList.add('usm-modal-open');
                resetFormState();
            };

            const closeModal = () => {
                overlay.classList.remove('is-active');
                document.body.classList.remove('usm-modal-open');
                setTimeout(() => {
                    resetFormState();
                }, 400);
            };

            const resetFormState = () => {
                if (form) form.reset();
                if (feedback) {
                    feedback.className = 'usm-feedback';
                    feedback.textContent = '';
                }
                if (submitBtn) {
                    submitBtn.classList.remove('is-loading', 'is-hidden');
                    submitBtn.disabled = false;
                }
            };

            if (closeBtn) closeBtn.addEventListener('click', (e) => {
                e.preventDefault();
                closeModal();
            });

            if (overlay) {
                overlay.addEventListener('click', (e) => {
                    if (e.target === overlay) closeModal();
                });
            }

            if (form) {
                form.addEventListener('submit', function(e) {
                    e.preventDefault();
                    
                    submitBtn.classList.add('is-loading');
                    submitBtn.disabled = true;
                    feedback.className = 'usm-feedback';
                    feedback.textContent = '';

                    const formData = new FormData(form);
                    formData.append('action', 'usm_submit_story');
                    formData.append('usm_nonce', usm_vars.nonce);

                    fetch(usm_vars.ajax_url, {
                        method: 'POST',
                        body: formData
                    })
                    .then(response => {
                        if (!response.ok) throw new Error('Network response was not ok');
                        return response.json();
                    })
                    .then(data => {
                        submitBtn.classList.remove('is-loading');

                        if (data.success) {
                            feedback.classList.add('success');
                            feedback.textContent = data.data.message;
                            // Optional: Close modal after 3 seconds
                            setTimeout(closeModal, 3000);
                        } else {
                            submitBtn.disabled = false;
                            feedback.classList.add('error');
                            feedback.textContent = data.data.message || 'An error occurred. Please try again.';
                        }
                    })
                    .catch(error => {
                        submitBtn.classList.remove('is-loading');
                        submitBtn.disabled = false;
                        feedback.classList.add('error');
                        feedback.textContent = 'Server error. Please try again.';
                        console.error('Error:', error);
                    });
                });
            }
        });
    ");
}
add_action('wp_enqueue_scripts', 'usm_enqueue_assets');

/**
 * FRONT-END: Render Modal in Footer
 */
function usm_render_modal() {
    if (is_admin()) return;
    ?>
    <div id="usm-modal-overlay" class="usm-modal-overlay" aria-hidden="true">
        <div id="usm-modal-card" class="usm-modal-card" role="dialog" aria-labelledby="usm-title">
            <button id="usm-modal-close" class="usm-modal-close" aria-label="Close modal">&times;</button>
            <div class="usm-modal-header">
                <h2 id="usm-title" class="usm-modal-title"><?php _e('Share Your Story', 'untold-stories'); ?></h2>
                <p class="usm-modal-subtitle"><?php _e('Your voice matters. Submit your untold story below.', 'untold-stories'); ?></p>
            </div>
            <form id="usm-submission-form" class="usm-form">
                <div class="usm-form-group">
                    <label for="usm-story-title"><?php _e('Story Title', 'untold-stories'); ?> <span class="required">*</span></label>
                    <input type="text" id="usm-story-title" name="story_title" required placeholder="<?php esc_attr_e('Give your story a title...', 'untold-stories'); ?>">
                </div>

                <div class="usm-form-group">
                    <label for="usm-author-alias"><?php _e('Author Alias / Name', 'untold-stories'); ?></label>
                    <input type="text" id="usm-author-alias" name="author_alias" placeholder="<?php esc_attr_e('Anonymous', 'untold-stories'); ?>">
                </div>

                <div class="usm-form-group">
                    <label for="usm-story-content"><?php _e('The Story Content', 'untold-stories'); ?> <span class="required">*</span></label>
                    <textarea id="usm-story-content" name="story_content" required rows="6" placeholder="<?php esc_attr_e('Write your story here...', 'untold-stories'); ?>"></textarea>
                </div>

                <div id="usm-form-feedback" class="usm-feedback"></div>

                <button type="submit" id="usm-submit-btn" class="usm-submit-button">
                    <span class="btn-text"><?php _e('SUBMIT STORY', 'untold-stories'); ?></span>
                    <span class="btn-loader"></span>
                </button>
            </form>
        </div>
    </div>
    <?php
}
add_action('wp_footer', 'usm_render_modal');

/**
 * AJAX HANDLER: Process Story Submission
 */
function usm_handle_ajax_submission() {
    if (!isset($_POST['usm_nonce']) || !wp_verify_nonce($_POST['usm_nonce'], 'usm_submission_nonce')) {
        wp_send_json_error(array('message' => __('Security check failed. Please refresh the page.', 'untold-stories')));
    }

    $title   = isset($_POST['story_title']) ? sanitize_text_field($_POST['story_title']) : '';
    $alias   = !empty($_POST['author_alias']) ? sanitize_text_field($_POST['author_alias']) : 'Anonymous';
    $content = isset($_POST['story_content']) ? wp_kses_post($_POST['story_content']) : '';

    if (empty($title) || empty($content)) {
        wp_send_json_error(array('message' => __('Please fill in all required fields.', 'untold-stories')));
    }

    $post_data = array(
        'post_title'   => $title,
        'post_content' => $content,
        'post_status'  => 'pending',
        'post_type'    => 'survivor_story',
    );

    $post_id = wp_insert_post($post_data, true);

    if (is_wp_error($post_id)) {
        wp_send_json_error(array('message' => __('Failed to save story: ', 'untold-stories') . $post_id->get_error_message()));
    }

    update_post_meta($post_id, '_author_alias', $alias);

    $admin_email = get_option('usm_admin_notification_email', get_option('admin_email'));
    $edit_link   = get_edit_post_link($post_id, 'url');
    $subject     = sprintf(__('New Survivor Story Submission: %s', 'untold-stories'), $title);
    
    $message  = __("A new story has been submitted and is pending review.", "untold-stories") . "\n\n";
    $message .= __("Title: ", "untold-stories") . $title . "\n";
    $message .= __("Author Alias: ", "untold-stories") . $alias . "\n";
    $message .= __("Excerpt: ", "untold-stories") . wp_trim_words($content, 20) . "\n\n";
    $message .= __("Review and Approve here: ", "untold-stories") . $edit_link;

    $email_sent = wp_mail($admin_email, $subject, $message);
    if (!$email_sent) {
        error_log('Untold Stories: Email notification failed to send to ' . $admin_email);
    }

    wp_send_json_success(array('message' => __('Thank you! Your story has been submitted for review.', 'untold-stories')));
}
add_action('wp_ajax_usm_submit_story', 'usm_handle_ajax_submission');
add_action('wp_ajax_nopriv_usm_submit_story', 'usm_handle_ajax_submission');
