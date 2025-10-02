/*
# [Initial Schema Setup]
This script sets up the initial database schema for the CloakGhost SaaS application. It creates tables for plans, user profiles (linked to Supabase Auth), and financial transactions. It also establishes Row Level Security (RLS) policies to ensure data privacy and automates profile creation for new users via a database trigger.

## Query Description: This operation is structural and foundational. It does not modify or delete any existing data, as it only creates new tables, types, functions, and triggers. It is safe to run on a new or empty project. It establishes the core data architecture required for the application to function.

## Metadata:
- Schema-Category: ["Structural"]
- Impact-Level: ["Low"]
- Requires-Backup: false
- Reversible: true

## Structure Details:
- Tables Created: `plans`, `profiles`, `transactions`
- Types Created: `transaction_status`
- Functions Created: `handle_new_user`
- Triggers Created: `on_auth_user_created`

## Security Implications:
- RLS Status: Enabled on `plans`, `profiles`, `transactions`.
- Policy Changes: Yes, new policies are created to restrict data access.
- Auth Requirements: Policies are based on `auth.uid()` and `auth.role()`.

## Performance Impact:
- Indexes: Primary keys and foreign keys are indexed by default.
- Triggers: A trigger is added to `auth.users` which runs once on user creation. Impact is minimal.
- Estimated Impact: Low performance impact. This is a standard setup for user-based applications.
*/

-- 1. Create a table for subscription plans
CREATE TABLE public.plans (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  name text NOT NULL,
  price_monthly numeric(10, 2) NOT NULL DEFAULT 0,
  features jsonb,
  CONSTRAINT plans_pkey PRIMARY KEY (id)
);
COMMENT ON TABLE public.plans IS 'Stores subscription plan details.';

-- 2. Create a table for public user profiles
CREATE TABLE public.profiles (
  id uuid NOT NULL,
  updated_at timestamptz,
  full_name text,
  avatar_url text,
  plan_id uuid,
  CONSTRAINT profiles_pkey PRIMARY KEY (id),
  CONSTRAINT profiles_id_fkey FOREIGN KEY (id) REFERENCES auth.users(id) ON DELETE CASCADE,
  CONSTRAINT profiles_plan_id_fkey FOREIGN KEY (plan_id) REFERENCES public.plans(id) ON DELETE SET NULL
);
COMMENT ON TABLE public.profiles IS 'Stores public profile information for each user.';

-- 3. Create an ENUM type for transaction statuses
CREATE TYPE public.transaction_status AS ENUM ('completed', 'pending', 'failed');

-- 4. Create a table for transactions
CREATE TABLE public.transactions (
    id bigserial NOT NULL,
    profile_id uuid NOT NULL,
    amount numeric(10, 2) NOT NULL,
    status public.transaction_status NOT NULL DEFAULT 'pending',
    created_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT transactions_pkey PRIMARY KEY (id),
    CONSTRAINT transactions_profile_id_fkey FOREIGN KEY (profile_id) REFERENCES public.profiles(id) ON DELETE CASCADE
);
COMMENT ON TABLE public.transactions IS 'Stores financial transactions for users.';

-- 5. Set up Row Level Security (RLS)
ALTER TABLE public.plans ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.transactions ENABLE ROW LEVEL SECURITY;

-- 6. Create RLS policies
CREATE POLICY "Allow authenticated read access to plans" ON public.plans FOR SELECT USING (auth.role() = 'authenticated');
CREATE POLICY "Allow individual read access to their own profile" ON public.profiles FOR SELECT USING (auth.uid() = id);
CREATE POLICY "Allow individual update access to their own profile" ON public.profiles FOR UPDATE USING (auth.uid() = id);
CREATE POLICY "Allow individual read access to their own transactions" ON public.transactions FOR SELECT USING (auth.uid() = profile_id);

-- 7. Create a function to automatically create a profile for a new user
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS trigger
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = public
AS $$
BEGIN
  INSERT INTO public.profiles (id, full_name, avatar_url)
  VALUES (new.id, new.raw_user_meta_data->>'full_name', new.raw_user_meta_data->>'avatar_url');
  RETURN new;
END;
$$;

-- 8. Create a trigger to execute the function after a new user signs up
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE PROCEDURE public.handle_new_user();

-- 9. Insert some sample plans for initial setup
INSERT INTO public.plans (name, price_monthly, features) VALUES
('Basic', 19.99, '["1 Domínio", "100,000 Requests", "Proteção Básica"]'),
('Pro', 79.99, '["10 Domínios", "1,000,000 Requests", "Proteção Avançada", "Suporte Prioritário"]'),
('Enterprise', 499.99, '["Domínios Ilimitados", "Requests Ilimitados", "Todas as Proteções", "Suporte Dedicado"]');
