export type Json =
  | string
  | number
  | boolean
  | null
  | { [key: string]: Json | undefined }
  | Json[]

export type UserRole = "admin" | "client"

export interface Database {
  public: {
    Tables: {
      domains: {
        Row: {
          id: string
          name: string
          created_at: string
          user_id: string
          status: "pending_verification" | "active" | "error"
          verified_at: string | null
        }
        Insert: {
          id?: string
          name: string
          created_at?: string
          user_id: string
          status?: "pending_verification" | "active" | "error"
          verified_at?: string | null
        }
        Update: {
          id?: string
          name?: string
          created_at?: string
          user_id?: string
          status?: "pending_verification" | "active" | "error"
          verified_at?: string | null
        }
      }
      plans: {
        Row: {
          id: string
          name: string
          price: number
          features: Json | null
        }
        Insert: {
          id?: string
          name: string
          price: number
          features?: Json | null
        }
        Update: {
          id?: string
          name?: string
          price?: number
          features?: Json | null
        }
      }
      profiles: {
        Row: {
          id: string
          created_at: string
          full_name: string | null
          avatar_url: string | null
          email: string | null
          plan_id: string | null
          role: UserRole
        }
        Insert: {
          id: string
          created_at?: string
          full_name?: string | null
          avatar_url?: string | null
          email?: string | null
          plan_id?: string | null
          role?: UserRole
        }
        Update: {
          id?: string
          created_at?: string
          full_name?: string | null
          avatar_url?: string | null
          email?: string | null
          plan_id?: string | null
          role?: UserRole
        }
      }
      transactions: {
        Row: {
          id: string
          created_at: string
          amount: number
          status: string
          user_id: string
          plan_id: string
        }
        Insert: {
          id?: string
          created_at?: string
          amount: number
          status: string
          user_id: string
          plan_id: string
        }
        Update: {
          id?: string
          created_at?: string
          amount?: number
          status?: string
          user_id?: string
          plan_id?: string
        }
      }
      settings: {
        Row: {
          id: string
          key: string
          value: string | null
          created_at: string
        }
        Insert: {
          id?: string
          key: string
          value?: string | null
          created_at?: string
        }
        Update: {
          id?: string
          key?: string
          value?: string | null
          created_at?: string
        }
      }
      logs: {
        Row: {
          id: number
          user_id: string | null
          domain_id: string | null
          created_at: string
          type: string
          description: string | null
          ip_address: string | null
          country_code: string | null
          metadata: Json | null
        }
        Insert: {
          id?: number
          user_id?: string | null
          domain_id?: string | null
          created_at?: string
          type: string
          description?: string | null
          ip_address?: string | null
          country_code?: string | null
          metadata?: Json | null
        }
        Update: {
          id?: number
          user_id?: string | null
          domain_id?: string | null
          created_at?: string
          type?: string
          description?: string | null
          ip_address?: string | null
          country_code?: string | null
          metadata?: Json | null
        }
      }
      alerts: {
        Row: {
          id: number
          user_id: string
          domain_id: string | null
          created_at: string
          type: string
          description: string
          severity: string
          is_read: boolean
          metadata: Json | null
        }
        Insert: {
          id?: number
          user_id: string
          domain_id?: string | null
          created_at?: string
          type: string
          description: string
          severity?: string
          is_read?: boolean
          metadata?: Json | null
        }
        Update: {
          id?: number
          user_id?: string
          domain_id?: string | null
          created_at?: string
          type?: string
          description?: string
          severity?: string
          is_read?: boolean
          metadata?: Json | null
        }
      }
      documentation_categories: {
        Row: {
          id: number
          name: string
          description: string | null
          slug: string
        }
        Insert: {
          id?: number
          name: string
          description?: string | null
          slug: string
        }
        Update: {
          id?: number
          name?: string
          description?: string | null
          slug?: string
        }
      }
      documentation_articles: {
        Row: {
          id: number
          category_id: number | null
          title: string
          slug: string
          content: string | null
          created_at: string
          updated_at: string | null
        }
        Insert: {
          id?: number
          category_id?: number | null
          title: string
          slug: string
          content?: string | null
          created_at?: string
          updated_at?: string | null
        }
        Update: {
          id?: number
          category_id?: number | null
          title?: string
          slug?: string
          content?: string | null
          created_at?: string
          updated_at?: string | null
        }
      }
      support_tickets: {
        Row: {
          id: number
          user_id: string
          created_at: string
          subject: string
          description: string
          status: string
          priority: string
        }
        Insert: {
          id?: number
          user_id: string
          created_at?: string
          subject: string
          description: string
          status?: string
          priority?: string
        }
        Update: {
          id?: number
          user_id?: string
          created_at?: string
          subject?: string
          description?: string
          status?: string
          priority?: string
        }
      }
    }
    Views: {
      [_ in never]: never
    }
    Functions: {
      [_ in never]: never
    }
    Enums: {
      user_role: "admin" | "client"
    }
    CompositeTypes: {
      [_ in never]: never
    }
  }
}

export type Plan = Database['public']['Tables']['plans']['Row'];
export type Profile = Database['public']['Tables']['profiles']['Row'];
export type Transaction = Database['public']['Tables']['transactions']['Row'];
export type Domain = Database['public']['Tables']['domains']['Row'];
export type Setting = Database['public']['Tables']['settings']['Row'];
export type Log = Database['public']['Tables']['logs']['Row'];
export type Alert = Database['public']['Tables']['alerts']['Row'];
export type DocumentationCategory = Database['public']['Tables']['documentation_categories']['Row'];
export type DocumentationArticle = Database['public']['Tables']['documentation_articles']['Row'];
export type SupportTicket = Database['public']['Tables']['support_tickets']['Row'];
